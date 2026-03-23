# carlospinoh.github.io
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Habilidades — Postproducción de Imagen y FX</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: system-ui, sans-serif; background: #fff; color: #1a1a1a; padding: 1.5rem; }
@media (prefers-color-scheme: dark) {
  body { background: #1a1a1a; color: #e0e0e0; }
  .clear-btn { border-color: #444; color: #aaa; }
  .clear-btn:hover { background: #2a2a2a; }
}
.wrap { max-width: 720px; margin: 0 auto; }
h1 { font-size: 15px; font-weight: 500; color: #555; margin-bottom: 16px; }
.legend { display: flex; gap: 16px; flex-wrap: wrap; margin-bottom: 14px; font-size: 12px; color: #666; align-items: center; }
.leg { display: flex; align-items: center; gap: 6px; }
.leg-dot { width: 10px; height: 10px; border-radius: 50%; }
.clear-btn { margin-left: auto; font-size: 11px; color: #666; background: none; border: 0.5px solid #ccc; border-radius: 6px; padding: 3px 10px; cursor: pointer; }
.clear-btn:hover { background: #f5f5f5; }
</style>
</head>
<body>
<div class="wrap">
  <h1>Habilidades de entrada y salida · Postproducción de Imagen y FX</h1>
  <div class="legend">
    <div class="leg"><div class="leg-dot" style="background:#7F77DD"></div> Lo que traes</div>
    <div class="leg"><div class="leg-dot" style="background:#D85A30"></div> Líneas de dominio</div>
    <div class="leg"><div class="leg-dot" style="background:#1D9E75"></div> Lo que desarrollas</div>
    <button class="clear-btn" onclick="clearAll()">Limpiar selección</button>
  </div>

<svg width="100%" viewBox="0 0 680 820" id="diagram">
<defs>
  <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
    <path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
  </marker>
</defs>
<g id="lines-layer"></g>
<g id="nodes-layer"></g>
</svg>
</div>

<script>
const IN_SKILLS = [
  { id: 'diseno',       label: 'Gusto por el diseño',         y: 44  },
  { id: 'narrativa',    label: 'Gusto por contar historias',  y: 88  },
  { id: 'visual',       label: 'Ojo visual / estético',       y: 132 },
  { id: 'observacion',  label: 'Capacidad de observación',    y: 176 },
  { id: 'musica',       label: 'Interés por la música',       y: 220 },
  { id: 'ritmo',        label: 'Sentido del ritmo',           y: 264 },
  { id: 'espacial',     label: 'Pensamiento espacial',        y: 308 },
  { id: 'paciencia',    label: 'Paciencia y detalle',         y: 352 },
  { id: 'curiosidad',   label: 'Curiosidad por herramientas', y: 396 },
  { id: 'logica',       label: 'Pensamiento lógico',          y: 440 },
  { id: 'frustracion',  label: 'Tolerancia a la frustración', y: 484 },
  { id: 'videojuegos',  label: 'Experiencia con videojuegos', y: 528 },
  { id: 'experimental', label: 'Gusto por lo experimental',   y: 572 },
];

const DOMAINS = [
  { id: 'motion',    label: 'Motion graphics', y: 100 },
  { id: 'composit',  label: 'Compositing',      y: 210 },
  { id: 'color',     label: 'Colorización',     y: 320 },
  { id: 'animacion', label: 'Animación',         y: 430 },
  { id: 'sim',       label: 'Simulación',        y: 530 },
  { id: 'cine',      label: 'Cinemáticas',       y: 630 },
];

const OUT_SKILLS = [
  { id: 'sw',       label: 'Dominio de software',          y: 80  },
  { id: 'flujo',    label: 'Flujo de trabajo profesional',  y: 168 },
  { id: 'tecnica',  label: 'Técnica específica por área',   y: 256 },
  { id: 'criterio', label: 'Criterio estético propio',     y: 344 },
  { id: 'colabo',   label: 'Trabajo colaborativo',          y: 432 },
  { id: 'entrega',  label: 'Protocolo de entrega',          y: 520 },
];

const IN_CONNECTIONS = [
  ['diseno','motion'],['diseno','composit'],['diseno','animacion'],['diseno','cine'],
  ['narrativa','composit'],['narrativa','color'],['narrativa','animacion'],['narrativa','cine'],
  ['visual','motion'],['visual','composit'],['visual','color'],['visual','animacion'],['visual','cine'],
  ['observacion','composit'],['observacion','color'],['observacion','animacion'],
  ['musica','motion'],['musica','color'],['musica','cine'],
  ['ritmo','motion'],['ritmo','color'],['ritmo','animacion'],
  ['espacial','animacion'],['espacial','sim'],['espacial','cine'],
  ['paciencia','color'],['paciencia','composit'],['paciencia','animacion'],
  ['curiosidad','motion'],['curiosidad','composit'],['curiosidad','animacion'],['curiosidad','sim'],['curiosidad','cine'],
  ['logica','sim'],['logica','animacion'],['logica','composit'],
  ['frustracion','motion'],['frustracion','composit'],['frustracion','animacion'],['frustracion','sim'],['frustracion','cine'],
  ['videojuegos','sim'],['videojuegos','cine'],['videojuegos','animacion'],
  ['experimental','sim'],['experimental','motion'],['experimental','composit'],
];

const OUT_CONNECTIONS = [
  ['motion','sw'],['motion','flujo'],['motion','tecnica'],['motion','criterio'],['motion','entrega'],
  ['composit','sw'],['composit','flujo'],['composit','tecnica'],['composit','criterio'],['composit','colabo'],['composit','entrega'],
  ['color','sw'],['color','flujo'],['color','tecnica'],['color','criterio'],['color','entrega'],
  ['animacion','sw'],['animacion','flujo'],['animacion','tecnica'],['animacion','criterio'],['animacion','colabo'],['animacion','entrega'],
  ['sim','sw'],['sim','flujo'],['sim','tecnica'],['sim','colabo'],['sim','entrega'],
  ['cine','sw'],['cine','flujo'],['cine','tecnica'],['cine','criterio'],['cine','colabo'],['cine','entrega'],
];

const IX = 16, IW = 188, DX = 248, DW = 184, OX = 476, OW = 192, RH = 30, RX = 7;
const IN_COL = '#7F77DD', DOM_COL = '#D85A30', OUT_COL = '#1D9E75';
const selected = { in: new Set(), domain: new Set(), out: new Set() };

function hasSelection() {
  return selected.in.size > 0 || selected.domain.size > 0 || selected.out.size > 0;
}

function toggle(side, id) {
  if (selected[side].has(id)) selected[side].delete(id);
  else selected[side].add(id);
  render();
}

function clearAll() {
  selected.in.clear(); selected.domain.clear(); selected.out.clear();
  render();
}

function isLineActive(sk, dm, fromOut) {
  if (!hasSelection()) return false;
  if (!fromOut) return selected.in.has(sk) || selected.domain.has(dm);
  return selected.domain.has(sk) || selected.out.has(dm);
}

function isNodeDim(side, id) {
  if (!hasSelection()) return false;
  if (selected[side].has(id)) return false;
  const inSet = selected.in, dSet = selected.domain, oSet = selected.out;
  if (side === 'in') {
    if (inSet.size > 0) return true;
    return !IN_CONNECTIONS.filter(([,dm]) => dSet.has(dm)).map(([s]) => s).includes(id);
  }
  if (side === 'domain') {
    if (dSet.size > 0) return true;
    const fromIn  = IN_CONNECTIONS.filter(([sk]) => inSet.has(sk)).map(([,d]) => d);
    const fromOut = OUT_CONNECTIONS.filter(([,sk]) => oSet.has(sk)).map(([d]) => d);
    return !fromIn.includes(id) && !fromOut.includes(id);
  }
  if (side === 'out') {
    if (oSet.size > 0) return true;
    return !OUT_CONNECTIONS.filter(([dm]) => dSet.has(dm)).map(([,s]) => s).includes(id);
  }
  return false;
}

const svg = document.getElementById('diagram');
const linesLayer = document.getElementById('lines-layer');
const nodesLayer = document.getElementById('nodes-layer');

function drawLines() {
  linesLayer.innerHTML = '';
  IN_CONNECTIONS.forEach(([sk, dm]) => {
    const skill  = IN_SKILLS.find(x => x.id === sk);
    const domain = DOMAINS.find(x => x.id === dm);
    const x1 = IX+IW, y1 = skill.y+RH/2, x2 = DX, y2 = domain.y+RH/2, mx = (x1+x2)/2;
    const active = isLineActive(sk, dm, false);
    const p = document.createElementNS('http://www.w3.org/2000/svg','path');
    p.setAttribute('d',`M${x1},${y1} C${mx},${y1} ${mx},${y2} ${x2},${y2}`);
    p.setAttribute('fill','none'); p.setAttribute('stroke',IN_COL);
    p.setAttribute('stroke-width', active ? 2 : 0.8);
    p.setAttribute('opacity', hasSelection() ? (active ? 0.85 : 0.04) : 0.18);
    p.setAttribute('stroke-linecap','round');
    linesLayer.appendChild(p);
  });
  OUT_CONNECTIONS.forEach(([dm, sk]) => {
    const domain = DOMAINS.find(x => x.id === dm);
    const skill  = OUT_SKILLS.find(x => x.id === sk);
    const x1 = DX+DW, y1 = domain.y+RH/2, x2 = OX, y2 = skill.y+RH/2, mx = (x1+x2)/2;
    const active = isLineActive(dm, sk, true);
    const p = document.createElementNS('http://www.w3.org/2000/svg','path');
    p.setAttribute('d',`M${x1},${y1} C${mx},${y1} ${mx},${y2} ${x2},${y2}`);
    p.setAttribute('fill','none'); p.setAttribute('stroke',OUT_COL);
    p.setAttribute('stroke-width', active ? 2 : 0.8);
    p.setAttribute('opacity', hasSelection() ? (active ? 0.85 : 0.04) : 0.18);
    p.setAttribute('stroke-linecap','round');
    linesLayer.appendChild(p);
  });
}

function makeNode(x, y, w, label, col, side, id) {
  const isSel = selected[side].has(id);
  const dim   = isNodeDim(side, id);
  const g = document.createElementNS('http://www.w3.org/2000/svg','g');
  g.style.cursor = 'pointer';
  g.setAttribute('opacity', dim ? '0.2' : '1');
  const rect = document.createElementNS('http://www.w3.org/2000/svg','rect');
  rect.setAttribute('x',x); rect.setAttribute('y',y);
  rect.setAttribute('width',w); rect.setAttribute('height',RH); rect.setAttribute('rx',RX);
  rect.setAttribute('fill', isSel ? col : col+'1E');
  rect.setAttribute('stroke',col); rect.setAttribute('stroke-width', isSel ? 1.5 : 0.5);
  const text = document.createElementNS('http://www.w3.org/2000/svg','text');
  text.setAttribute('x', x+w/2); text.setAttribute('y', y+RH/2);
  text.setAttribute('text-anchor','middle'); text.setAttribute('dominant-baseline','central');
  text.setAttribute('font-size','11'); text.setAttribute('font-weight', isSel ? '500' : '400');
  text.setAttribute('fill', isSel ? '#fff' : col);
  text.textContent = label;
  g.appendChild(rect); g.appendChild(text);
  g.addEventListener('click', () => toggle(side, id));
  return g;
}

function makeColLabel(x, w, text, y) {
  const t = document.createElementNS('http://www.w3.org/2000/svg','text');
  t.setAttribute('x', x+w/2); t.setAttribute('y', y);
  t.setAttribute('text-anchor','middle'); t.setAttribute('font-size','10');
  t.setAttribute('font-weight','500'); t.setAttribute('fill','#888780');
  t.setAttribute('letter-spacing','0.06em'); t.textContent = text;
  return t;
}

function drawNodes() {
  nodesLayer.innerHTML = '';
  nodesLayer.appendChild(makeColLabel(IX, IW, 'LO QUE TRAES', 24));
  nodesLayer.appendChild(makeColLabel(DX, DW, 'LÍNEAS DE DOMINIO', 24));
  nodesLayer.appendChild(makeColLabel(OX, OW, 'LO QUE DESARROLLAS', 24));
  IN_SKILLS.forEach(s  => nodesLayer.appendChild(makeNode(IX, s.y, IW, s.label, IN_COL,  'in',     s.id)));
  DOMAINS.forEach(d    => nodesLayer.appendChild(makeNode(DX, d.y, DW, d.label, DOM_COL, 'domain', d.id)));
  OUT_SKILLS.forEach(s => nodesLayer.appendChild(makeNode(OX, s.y, OW, s.label, OUT_COL, 'out',    s.id)));
}

function render() { drawLines(); drawNodes(); }
render();
</script>
</body>
</html>
