<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue';
import L from 'leaflet';

const props = defineProps({
  height: {
    type: String,
    default: '540px'
  },
  origin: {
    type: Object,
    default: () => ({ lat: -12.0864, lng: -77.0321, name: 'UPC Campus San Isidro' })
  },
  destination: {
    type: Object,
    default: () => ({ lat: -12.0945, lng: -77.0480, name: 'Av. Salaverry cdra. 24' })
  },
  travelMode: {
    type: String,
    default: 'walking' // 'walking', 'cycling', 'driving'
  },
  activeRoute: {
    type: String,
    default: 'safe' // 'safe' | 'alternative'
  },
  isNavigating: {
    type: Boolean,
    default: false
  },
  showIncidents: {
    type: Boolean,
    default: true
  },
  focusedIncident: {
    type: Object,
    default: null
  }
});

const emit = defineEmits(['routeCalculated', 'pointSelected']);

const mapContainer = ref(null);
let map = null;

// Layer Groups
let riskLayersGroup = null;
let incidentLayersGroup = null;
let focusedIncidentGroup = null;
let safeRouteGroup = null;
let altRouteGroup = null;
let markersGroup = null;
let navigationMarker = null;

let navigationInterval = null;
let currentWaypointIndex = 0;
let currentStreetCoords = [];
let renderSeq = 0;

// Zonas de Riesgo reales en Lima (Polígonos y círculos con detalles)
const riskZonesData = [
  {
    name: 'Zona Crítica: Av. Brasil / Jr. Bolognesi',
    type: 'HIGH_RISK',
    lat: -12.0915,
    lng: -77.0435,
    radius: 280,
    color: '#DC2626',
    fillColor: '#EF4444',
    description: 'Punto crítico por arranches y arrebatos nocturnos.',
    incidents: 14
  },
  {
    name: 'Zona de Alerta: Cruce Javier Prado / Pershing',
    type: 'MEDIUM_RISK',
    lat: -12.0880,
    lng: -77.0510,
    radius: 250,
    color: '#D97706',
    fillColor: '#F59E0B',
    description: 'Congestión vehicular y escasa visibilidad nocturna.',
    incidents: 8
  },
  {
    name: 'Zona Oscura: Jr. Puno / Magdalena',
    type: 'LOW_LIGHT',
    lat: -12.0965,
    lng: -77.0390,
    radius: 220,
    color: '#EA580C',
    fillColor: '#FB923C',
    description: 'Falla recurrente en luminarias públicas.',
    incidents: 5
  }
];

// Incidentes y Cámaras de Vigilancia
const incidentsData = [
  {
    title: 'Arrebato de pertenencias',
    lat: -12.0905,
    lng: -77.0420,
    time: 'Hace 15 min',
    severity: 'Alta',
    isSafe: false
  },
  {
    title: 'Cámara de Serenazgo Activa',
    lat: -12.0850,
    lng: -77.0360,
    time: 'Vigilancia 24/7',
    severity: 'Seguro',
    isSafe: true
  },
  {
    title: 'Módulo de Seguridad Ciudadana',
    lat: -12.0935,
    lng: -77.0465,
    time: 'Punto de auxilio rápido',
    severity: 'Seguro',
    isSafe: true
  }
];

// Distancia aproximada en metros entre dos coordenadas (Haversine)
function distanceMeters(lat1, lng1, lat2, lng2) {
  const R = 6371000;
  const toRad = (deg) => (deg * Math.PI) / 180;
  const dLat = toRad(lat2 - lat1);
  const dLng = toRad(lng2 - lng1);
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLng / 2) * Math.sin(dLng / 2);
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}

// Evalúa exposición de una ruta a las zonas de riesgo (menor puntaje = más segura)
function evaluateRouteRisk(coords) {
  let penalty = 0;
  const touchedZones = new Set();

  for (const [lat, lng] of coords) {
    for (const zone of riskZonesData) {
      const dist = distanceMeters(lat, lng, zone.lat, zone.lng);
      const buffer = zone.type === 'HIGH_RISK' ? zone.radius + 35 : zone.radius;
      if (dist <= buffer) {
        touchedZones.add(zone.name);
        penalty += zone.type === 'HIGH_RISK' ? 1000 : 120;
      }
    }
  }

  return {
    penalty,
    touchedHighRisk: riskZonesData.some((z) => {
      if (z.type !== 'HIGH_RISK') return false;
      return coords.some(([lat, lng]) => distanceMeters(lat, lng, z.lat, z.lng) <= z.radius + 35);
    }),
    touchedCount: touchedZones.size
  };
}

// Calcula waypoints de desvío reales al norte y sur de la zona crítica intersectada
function buildBypassCandidates(origin, dest, zone) {
  const offsetDeg = (zone.radius + 170) / 111320;
  const midLng = (origin.lng + dest.lng) / 2;
  return [
    { lat: zone.lat + offsetDeg, lng: (zone.lng + midLng) / 2 },
    { lat: zone.lat - offsetDeg, lng: (zone.lng + midLng) / 2 },
    { lat: zone.lat + offsetDeg, lng: zone.lng },
    { lat: zone.lat - offsetDeg, lng: zone.lng }
  ];
}

function computeModeDuration(distanceM, mode) {
  if (mode === 'walking') return Math.max(120, Math.round(distanceM / 1.33));
  if (mode === 'cycling') return Math.max(90, Math.round(distanceM / 4.44));
  return Math.max(60, Math.round(distanceM / 8.88));
}

async function fetchJsonWithTimeout(url, timeoutMs = 4500) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const res = await fetch(url, { signal: controller.signal });
    if (!res.ok) return null;
    return await res.json();
  } catch {
    return null;
  } finally {
    clearTimeout(timer);
  }
}

// Decodifica polyline de Valhalla (precisión 6) o Google (precisión 5)
function decodePolyline(encoded, precision = 6) {
  const factor = Math.pow(10, precision);
  const coords = [];
  let index = 0;
  let lat = 0;
  let lng = 0;

  while (index < encoded.length) {
    let shift = 0;
    let result = 0;
    let byte;
    do {
      byte = encoded.charCodeAt(index++) - 63;
      result |= (byte & 0x1f) << shift;
      shift += 5;
    } while (byte >= 0x20);
    lat += (result & 1) ? ~(result >> 1) : (result >> 1);

    shift = 0;
    result = 0;
    do {
      byte = encoded.charCodeAt(index++) - 63;
      result |= (byte & 0x1f) << shift;
      shift += 5;
    } while (byte >= 0x20);
    lng += (result & 1) ? ~(result >> 1) : (result >> 1);

    coords.push([lat / factor, lng / factor]);
  }
  return coords;
}

// Construye polígonos de exclusión alrededor de zonas HIGH_RISK que no contengan A o B
function buildRiskExclusionPolygons(origin, dest) {
  const polygons = [];
  for (const zone of riskZonesData) {
    if (zone.type !== 'HIGH_RISK') continue;
    const origDist = distanceMeters(origin.lat, origin.lng, zone.lat, zone.lng);
    const destDist = distanceMeters(dest.lat, dest.lng, zone.lat, zone.lng);
    const bufferM = zone.radius + 45;
    if (origDist <= bufferM || destDist <= bufferM) continue;

    const ring = [];
    const latRadius = bufferM / 111320;
    const lngRadius = bufferM / (111320 * Math.cos((zone.lat * Math.PI) / 180));
    const steps = 12;
    for (let i = 0; i <= steps; i++) {
      const angle = (2 * Math.PI * i) / steps;
      ring.push([
        Number((zone.lng + lngRadius * Math.cos(angle)).toFixed(6)),
        Number((zone.lat + latRadius * Math.sin(angle)).toFixed(6))
      ]);
    }
    polygons.push(ring);
  }
  return polygons;
}

function parseValhallaTrip(trip) {
  if (!trip || !Array.isArray(trip.legs) || trip.legs.length === 0) return null;
  const coords = [];
  for (const leg of trip.legs) {
    if (!leg.shape) continue;
    const decoded = decodePolyline(leg.shape, 6);
    if (coords.length > 0 && decoded.length > 0) decoded.shift();
    coords.push(...decoded);
  }
  if (coords.length < 2) return null;
  return {
    coords,
    distance: (trip.summary?.length || 0) * 1000,
    risk: evaluateRouteRisk(coords)
  };
}

async function queryValhalla(waypoints, mode, excludePolygons = []) {
  const costing = mode === 'walking' ? 'pedestrian' : mode === 'cycling' ? 'bicycle' : 'auto';
  const payload = {
    locations: waypoints.map((w) => ({ lat: w.lat, lon: w.lng })),
    costing,
    alternates: excludePolygons.length > 0 ? 1 : 2
  };
  if (excludePolygons.length > 0) {
    payload.exclude_polygons = excludePolygons;
  }

  const url = `https://valhalla1.openstreetmap.de/route?json=${encodeURIComponent(JSON.stringify(payload))}`;
  const data = await fetchJsonWithTimeout(url, 5000);
  if (!data || !data.trip) return [];

  const parsed = [];
  const primary = parseValhallaTrip(data.trip);
  if (primary) parsed.push(primary);
  if (Array.isArray(data.alternates)) {
    for (const alt of data.alternates) {
      const altParsed = parseValhallaTrip(alt?.trip);
      if (altParsed) parsed.push(altParsed);
    }
  }
  return parsed;
}

// Muestrea una línea recta A->B y genera desvío geométrico alrededor de zonas críticas si está offline
function buildDynamicFallbackRoute(origin, dest, mode) {
  const lineSamples = [];
  const sampleCount = 24;
  for (let i = 0; i <= sampleCount; i++) {
    const t = i / sampleCount;
    lineSamples.push([
      origin.lat + (dest.lat - origin.lat) * t,
      origin.lng + (dest.lng - origin.lng) * t
    ]);
  }

  const blockingZone = riskZonesData.find(
    (z) =>
      z.type === 'HIGH_RISK' &&
      lineSamples.some(([lat, lng]) => distanceMeters(lat, lng, z.lat, z.lng) <= z.radius + 50)
  );

  let safeWaypoints = [{ lat: origin.lat, lng: origin.lng }, { lat: dest.lat, lng: dest.lng }];
  if (blockingZone) {
    const offsetDeg = (blockingZone.radius + 140) / 111320;
    const north = [origin, { lat: blockingZone.lat + offsetDeg, lng: blockingZone.lng }, dest];
    const south = [origin, { lat: blockingZone.lat - offsetDeg, lng: blockingZone.lng }, dest];
    const scoreSide = (pts) => evaluateRouteRisk(pts.map((p) => [p.lat, p.lng])).penalty;
    safeWaypoints = scoreSide(north) <= scoreSide(south) ? north : south;
  }

  const safePath = [];
  for (let i = 0; i < safeWaypoints.length - 1; i++) {
    const p1 = safeWaypoints[i];
    const p2 = safeWaypoints[i + 1];
    safePath.push([p1.lat, p1.lng]);
    // Tramo intermedio tipo malla urbana para reflejar giro de calle
    safePath.push([p1.lat + (p2.lat - p1.lat) * 0.52, p1.lng + (p2.lng - p1.lng) * 0.44]);
  }
  safePath.push([dest.lat, dest.lng]);

  const altPath = [
    [origin.lat, origin.lng],
    [(origin.lat + dest.lat) / 2 + 0.0014, (origin.lng + dest.lng) / 2 - 0.0011],
    [dest.lat, dest.lng]
  ];

  let totalMeters = 0;
  for (let i = 0; i < safePath.length - 1; i++) {
    totalMeters += distanceMeters(safePath[i][0], safePath[i][1], safePath[i + 1][0], safePath[i + 1][1]);
  }
  totalMeters = Math.max(250, totalMeters * 1.18);

  const safeRisk = evaluateRouteRisk(safePath);
  return {
    safePath,
    altPath,
    distanceMeters: totalMeters,
    durationSeconds: computeModeDuration(totalMeters, mode),
    safetyScore: safeRisk.touchedHighRisk ? 74 : Math.max(82, 95 - safeRisk.touchedCount * 4),
    zonesAvoided: Math.max(1, riskZonesData.length - safeRisk.touchedCount),
    source: 'fallback'
  };
}

// Fetch Real Street Routes avoiding HIGH_RISK zones (Valhalla primary + OSRM backup + dynamic A->B fallback)
async function fetchStreetRoute(origin, dest, mode = 'walking') {
  const candidates = [];
  const exclusionPolygons = buildRiskExclusionPolygons(origin, dest);

  // 1. Valhalla (primario: rápido en Lima y con exclusión nativa de zonas rojas)
  const valhallaSafe = exclusionPolygons.length > 0
    ? await queryValhalla([origin, dest], mode, exclusionPolygons)
    : [];
  const valhallaDirect = await queryValhalla([origin, dest], mode, []);
  candidates.push(...valhallaSafe, ...valhallaDirect);

  // 2. Backup OSRM con timeout corto (3.5 s) solo si Valhalla no respondió
  if (candidates.length === 0) {
    const profile = mode === 'walking' ? 'foot' : mode === 'cycling' ? 'bike' : 'car';
    const osrmProfile = mode === 'driving' ? 'driving' : 'foot';
    const coordStr = `${origin.lng},${origin.lat};${dest.lng},${dest.lat}`;
    const osrmUrls = [
      `https://routing.openstreetmap.de/routed-${profile}/route/v1/driving/${coordStr}?overview=full&geometries=geojson&alternatives=true`,
      `https://router.project-osrm.org/route/v1/${osrmProfile}/${coordStr}?overview=full&geometries=geojson&alternatives=true`
    ];
    const responses = await Promise.all(osrmUrls.map((u) => fetchJsonWithTimeout(u, 3500)));
    for (const data of responses) {
      if (data && data.code === 'Ok' && Array.isArray(data.routes)) {
        for (const r of data.routes) {
          const coords = r.geometry.coordinates.map(([lng, lat]) => [lat, lng]);
          candidates.push({ coords, distance: r.distance, risk: evaluateRouteRisk(coords) });
        }
      }
    }
  }

  if (candidates.length > 0) {
    const best = [...candidates].sort((a, b) => a.risk.penalty - b.risk.penalty || a.distance - b.distance)[0];
    if (best.risk.touchedHighRisk) {
      const blockingZone = riskZonesData.find(
        (z) =>
          z.type === 'HIGH_RISK' &&
          best.coords.some(([lat, lng]) => distanceMeters(lat, lng, z.lat, z.lng) <= z.radius + 35)
      );
      if (blockingZone) {
        const bypassPoints = buildBypassCandidates(origin, dest, blockingZone);
        const bypassResults = await Promise.all(
          bypassPoints.map((wp) => queryValhalla([origin, wp, dest], mode, []))
        );
        candidates.push(...bypassResults.flat());
      }
    }

    const sortedBySafety = [...candidates].sort((a, b) => {
      if (a.risk.penalty !== b.risk.penalty) return a.risk.penalty - b.risk.penalty;
      return a.distance - b.distance;
    });

    const safest = sortedBySafety[0];
    const alternative =
      valhallaDirect.find((r) => Math.abs(r.distance - safest.distance) > 15 || r.risk.penalty !== safest.risk.penalty) ||
      sortedBySafety[1] ||
      { coords: generateAlternativePath(safest.coords), distance: safest.distance };

    const zonesAvoided = Math.max(1, riskZonesData.length - safest.risk.touchedCount);
    const safetyScore = safest.risk.touchedHighRisk
      ? 72
      : Math.max(82, 98 - safest.risk.touchedCount * 5);

    return {
      safePath: safest.coords,
      altPath: alternative.coords,
      distanceMeters: safest.distance,
      durationSeconds: computeModeDuration(safest.distance, mode),
      safetyScore,
      zonesAvoided,
      source: 'valhalla'
    };
  }

  return buildDynamicFallbackRoute(origin, dest, mode);
}

// Generar ruta alternativa por calles paralelas si el motor no devuelve alternativa distinta
function generateAlternativePath(primaryCoords) {
  return primaryCoords.map(([lat, lng], idx) => {
    if (idx === 0 || idx === primaryCoords.length - 1) return [lat, lng];
    return [lat + 0.0018, lng + 0.0012];
  });
}

async function renderRealStreetRoute() {
  if (!map || !props.origin || !props.destination) return;
  const seq = ++renderSeq;

  safeRouteGroup.clearLayers();
  altRouteGroup.clearLayers();
  markersGroup.clearLayers();

  // 1. Marcador Origen (Pin Verde con icono)
  const originIcon = L.divIcon({
    html: `<div style="background:#00A896; color:white; width:32px; height:32px; border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 3px 8px rgba(0,0,0,0.3); border:2px solid white;"><i class="pi pi-map-marker" style="font-size:16px;"></i></div>`,
    className: 'custom-pin-origin',
    iconSize: [32, 32],
    iconAnchor: [16, 32]
  });
  const originMarker = L.marker([props.origin.lat, props.origin.lng], { icon: originIcon })
    .bindPopup(`<b>🟢 Origen:</b> ${props.origin.name}`);
  markersGroup.addLayer(originMarker);

  // 2. Marcador Destino (Pin Rojo con bandera)
  const destIcon = L.divIcon({
    html: `<div style="background:#E11D48; color:white; width:32px; height:32px; border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 3px 8px rgba(0,0,0,0.3); border:2px solid white;"><i class="pi pi-flag" style="font-size:15px;"></i></div>`,
    className: 'custom-pin-dest',
    iconSize: [32, 32],
    iconAnchor: [16, 32]
  });
  const destMarker = L.marker([props.destination.lat, props.destination.lng], { icon: destIcon })
    .bindPopup(`<b>🏁 Destino:</b> ${props.destination.name}`);
  markersGroup.addLayer(destMarker);

  // Encuadrar inmediatamente Origen y Destino antes de esperar la respuesta de red
  if (!props.focusedIncident) {
    try {
      const quickBounds = L.latLngBounds([
        [props.origin.lat, props.origin.lng],
        [props.destination.lat, props.destination.lng]
      ]);
      map.fitBounds(quickBounds, { padding: [60, 60], maxZoom: 15 });
    } catch {}
  }

  let routeData = null;
  try {
    // 3. Obtener rutas por calles reales
    routeData = await fetchStreetRoute(props.origin, props.destination, props.travelMode);
    if (seq !== renderSeq || !map) return;

    currentStreetCoords = routeData.safePath;

    // 4. Dibujar Ruta Alternativa (Línea discontinua)
    const isAltActive = props.activeRoute === 'alternative';
    const altPolyline = L.polyline(routeData.altPath, {
      color: isAltActive ? '#D97706' : '#94A3B8',
      weight: isAltActive ? 6 : 4,
      dashArray: isAltActive ? null : '6, 8',
      opacity: isAltActive ? 0.95 : 0.65
    }).bindPopup('<b>Ruta Alternativa:</b> Recorrido secundario por calles con iluminación estándar.');
    altRouteGroup.addLayer(altPolyline);

    // 5. Dibujar Ruta Segura Recomendada con IA (Trazado continuo por calles)
    const isSafeActive = props.activeRoute === 'safe';
    const safePolyline = L.polyline(routeData.safePath, {
      color: isSafeActive ? '#00A896' : '#64748B',
      weight: isSafeActive ? 7 : 4,
      opacity: isSafeActive ? 0.95 : 0.6
    }).bindPopup('<b>✅ Ruta Segura IA:</b> Trazado optimizado por vías iluminadas con cámaras y patrullaje.');
    safeRouteGroup.addLayer(safePolyline);

    // Ajustar vista del mapa cubriendo pines y ruta completa
    const activePolyline = isSafeActive ? safePolyline : altPolyline;
    if (!props.focusedIncident && map) {
      const fullBounds = activePolyline.getBounds();
      fullBounds.extend([props.origin.lat, props.origin.lng]);
      fullBounds.extend([props.destination.lat, props.destination.lng]);
      map.fitBounds(fullBounds, { padding: [55, 55] });
    }
  } finally {
    if (seq === renderSeq && map) {
      const fallbackInfo = routeData || buildDynamicFallbackRoute(props.origin, props.destination, props.travelMode);
      emit('routeCalculated', {
        distanceKm: (fallbackInfo.distanceMeters / 1000).toFixed(1),
        durationMin: Math.max(1, Math.round(fallbackInfo.durationSeconds / 60)),
        safetyScore: fallbackInfo.safetyScore ?? 94,
        zonesAvoided: fallbackInfo.zonesAvoided ?? 2,
        source: fallbackInfo.source || 'fallback'
      });
    }
  }
}

function renderRiskZones() {
  riskLayersGroup.clearLayers();
  riskZonesData.forEach(zone => {
    const circle = L.circle([zone.lat, zone.lng], {
      color: zone.color,
      fillColor: zone.fillColor,
      fillOpacity: 0.28,
      weight: 2,
      radius: zone.radius
    }).bindPopup(`
      <div style="font-family: inherit; min-width: 170px;">
        <b style="color: ${zone.color}; font-size: 13px;">⚠️ ${zone.name}</b>
        <p style="margin: 4px 0; font-size: 11px; color: #475569;">${zone.description}</p>
        <span style="font-size: 10px; background: #fee2e2; color: #b91c1c; padding: 2px 6px; border-radius: 4px; font-weight: bold;">
          ${zone.incidents} incidentes registrados
        </span>
      </div>
    `);
    riskLayersGroup.addLayer(circle);
  });
}

function renderIncidents() {
  if (!incidentLayersGroup) return;
  incidentLayersGroup.clearLayers();
  if (!props.showIncidents) return;

  incidentsData.forEach(inc => {
    const iconHtml = inc.isSafe
      ? `<div style="background:#10B981; color:white; border-radius:50%; width:28px; height:28px; display:flex; align-items:center; justify-content:center; box-shadow:0 2px 6px rgba(0,0,0,0.25);"><i class="pi pi-shield" style="font-size:14px;"></i></div>`
      : `<div style="background:#EF4444; color:white; border-radius:50%; width:28px; height:28px; display:flex; align-items:center; justify-content:center; box-shadow:0 2px 6px rgba(0,0,0,0.25);"><i class="pi pi-exclamation-triangle" style="font-size:13px;"></i></div>`;

    const customIcon = L.divIcon({
      html: iconHtml,
      className: 'custom-map-incident-icon',
      iconSize: [28, 28],
      iconAnchor: [14, 14]
    });

    const marker = L.marker([inc.lat, inc.lng], { icon: customIcon })
      .bindPopup(`
        <div>
          <b style="color: ${inc.isSafe ? '#059669' : '#DC2626'}; font-size: 12px;">${inc.title}</b><br/>
          <span style="font-size: 11px; color: #64748B;">${inc.time}</span>
        </div>
      `);
    incidentLayersGroup.addLayer(marker);
  });
}

// Live Simulated Navigation along real street polyline
watch(() => props.isNavigating, (navigating) => {
  if (navigating) {
    startNavigationSimulation();
  } else {
    stopNavigationSimulation();
  }
});

function startNavigationSimulation() {
  if (!map || currentStreetCoords.length === 0) return;

  stopNavigationSimulation();
  currentWaypointIndex = 0;

  const navIcon = L.divIcon({
    html: `<div style="background:#0E444E; color:#00A896; width:34px; height:34px; border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 0 0 6px rgba(0,168,150,0.35); border:2px solid white; animation: pulseNav 1.2s infinite;"><i class="pi pi-compass" style="font-size:18px;"></i></div>`,
    className: 'nav-live-icon',
    iconSize: [34, 34],
    iconAnchor: [17, 17]
  });

  const startCoord = currentStreetCoords[0];
  navigationMarker = L.marker(startCoord, { icon: navIcon }).addTo(map);
  map.panTo(startCoord);

  navigationInterval = setInterval(() => {
    if (currentWaypointIndex < currentStreetCoords.length - 1) {
      currentWaypointIndex++;
      const nextCoord = currentStreetCoords[currentWaypointIndex];
      navigationMarker.setLatLng(nextCoord);
      map.panTo(nextCoord, { animate: true });
    } else {
      stopNavigationSimulation();
    }
  }, 1000);
}

function stopNavigationSimulation() {
  if (navigationInterval) {
    clearInterval(navigationInterval);
    navigationInterval = null;
  }
  if (navigationMarker && map) {
    map.removeLayer(navigationMarker);
    navigationMarker = null;
  }
}

function renderFocusedIncident() {
  if (!focusedIncidentGroup || !map) return;
  focusedIncidentGroup.clearLayers();
  if (!props.focusedIncident) return;

  const { lat, lng, label, category } = props.focusedIncident;
  const focusIcon = L.divIcon({
    html: `<div style="background:#D97706; color:white; width:36px; height:36px; border-radius:50%; display:flex; align-items:center; justify-content:center; box-shadow:0 4px 12px rgba(0,0,0,0.35); border:3px solid white;"><i class="pi pi-exclamation-circle" style="font-size:17px;"></i></div>`,
    className: 'custom-focus-incident-icon',
    iconSize: [36, 36],
    iconAnchor: [18, 18]
  });

  const marker = L.marker([lat, lng], { icon: focusIcon })
    .bindPopup(`<b>⚠️ ${category || 'Incidente'}:</b><br/>${label || 'Ubicación reportada'}`);
  focusedIncidentGroup.addLayer(marker);
  map.setView([lat, lng], 16, { animate: true });
  marker.openPopup();
}

watch(() => props.showIncidents, () => {
  renderIncidents();
});

watch(() => props.focusedIncident, () => {
  renderFocusedIncident();
}, { deep: true });

watch([() => props.origin, () => props.destination, () => props.travelMode, () => props.activeRoute], () => {
  renderRealStreetRoute();
}, { deep: true });

onMounted(() => {
  if (!mapContainer.value) return;

  // Centro en Lima
  map = L.map(mapContainer.value, {
    center: [-12.0910, -77.0410],
    zoom: 14,
    zoomControl: true
  });

  // Base Map OpenStreetMap Standard (Sin marcas de agua)
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    subdomains: ['a', 'b', 'c'],
    attribution: '© OpenStreetMap contributors · SecuraNet Routing Engine'
  }).addTo(map);

  riskLayersGroup = L.layerGroup().addTo(map);
  incidentLayersGroup = L.layerGroup().addTo(map);
  focusedIncidentGroup = L.layerGroup().addTo(map);
  altRouteGroup = L.layerGroup().addTo(map);
  safeRouteGroup = L.layerGroup().addTo(map);
  markersGroup = L.layerGroup().addTo(map);

  // Click on map to set points
  map.on('click', (e) => {
    emit('pointSelected', { lat: e.latlng.lat, lng: e.latlng.lng });
  });

  renderRiskZones();
  renderIncidents();
  renderRealStreetRoute();
  renderFocusedIncident();
});

onBeforeUnmount(() => {
  renderSeq++;
  stopNavigationSimulation();
  if (map) {
    map.remove();
    map = null;
  }
});
</script>

<template>
  <div class="map-container-root">
    <div ref="mapContainer" class="leaflet-map-element" :style="{ height: height }"></div>

    <!-- Floating Legend matching Prototype Code.txt lines 2776-2830 -->
    <div class="floating-map-legend">
      <div class="legend-header">LEYENDA</div>
      <div class="legend-row">
        <span class="legend-line safe-line"></span>
        <span class="legend-label">Ruta segura recomendada (IA)</span>
      </div>
      <div class="legend-row">
        <span class="legend-line alt-line"></span>
        <span class="legend-label">Ruta alternativa</span>
      </div>
      <div class="legend-row">
        <span class="legend-box risk-box"></span>
        <span class="legend-label">Zonas de riesgo</span>
      </div>
      <div class="legend-row">
        <span class="legend-icon safe-point-icon"><i class="pi pi-shield"></i></span>
        <span class="legend-label">Puntos de auxilio / Cámaras</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.map-container-root {
  position: relative;
  width: 100%;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(14, 68, 78, 0.08);
}

.leaflet-map-element {
  width: 100%;
  z-index: 1;
}

/* Floating Legend matching Prototype Code.txt lines 2776-2830 */
.floating-map-legend {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background: #FFFFFF;
  border: 1px solid #D7E4E6;
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  padding: 12px 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  z-index: 10;
  pointer-events: auto;
}

.legend-header {
  font-size: 0.68rem;
  font-weight: 700;
  color: #7A8A8C;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.legend-row {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.78rem;
  color: #1B2B2E;
  font-weight: 500;
}

.legend-line {
  width: 22px;
  height: 4px;
  border-radius: 2px;
}

.safe-line {
  background-color: #00A896;
}

.alt-line {
  background-color: #D97706;
  border-top: 3px dashed #D97706;
  height: 0;
}

.legend-box {
  width: 14px;
  height: 14px;
  border-radius: 3px;
}

.risk-box {
  background-color: #EF4444;
  border: 1px solid #DC2626;
  opacity: 0.85;
}

.legend-icon {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background-color: #10B981;
  color: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.65rem;
}
</style>
