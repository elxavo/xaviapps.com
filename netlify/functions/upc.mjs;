// Busca un código UPC/EAN en UPCitemdb desde el servidor de Netlify.
// UPCitemdb no permite llamadas directas desde el navegador (CORS), por eso este intermediario.
// Plan gratuito ("trial"): ~100 búsquedas al día por IP del servidor, sin clave.
// Publicado en: https://xaviapps.com/api/upc?code=049000028911

export default async (req) => {
  const url = new URL(req.url);
  const code = (url.searchParams.get("code") || "").replace(/\D/g, "");
  if (!/^\d{6,14}$/.test(code)) {
    return Response.json({ error: "Código no válido" }, { status: 400 });
  }

  // Solo para la propia web (evita que otros sitios gasten el cupo diario).
  const origin = req.headers.get("origin") || req.headers.get("referer") || "";
  if (origin && !/^https:\/\/([a-z0-9-]+\.)*(xaviapps\.com|netlify\.app)(\/|$)/i.test(origin)) {
    return Response.json({ error: "Origen no permitido" }, { status: 403 });
  }

  let r;
  try {
    r = await fetch(`https://api.upcitemdb.com/prod/trial/lookup?upc=${code}`, {
      headers: { Accept: "application/json" },
    });
  } catch {
    return Response.json({ error: "UPCitemdb no responde" }, { status: 502 });
  }
  if (r.status === 429) {
    return Response.json({ error: "Límite diario alcanzado" }, { status: 429 });
  }
  if (!r.ok) {
    return Response.json({ error: `UPCitemdb: HTTP ${r.status}` }, { status: 502 });
  }

  const data = await r.json();
  const item = data.items && data.items[0];
  const body = item
    ? { found: true, title: item.title, brand: item.brand || "", category: item.category || "", size: item.size || "" }
    : { found: false };
  // Los productos no cambian: cachear un día ahorra cupo.
  return Response.json(body, { headers: { "Cache-Control": "public, max-age=86400" } });
};

export const config = { path: "/api/upc" };
