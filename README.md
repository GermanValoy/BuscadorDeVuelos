# BuscadorDeVuelos
Buscador de vuelos baratos con alertas por mail.

Busca pasajes de Tucumán (TUC) a Florianópolis (FLN) en febrero de 2027
(saliendo desde el 1 y volviendo hasta el 28), con una estadía de 9 a 11 días,
para 3 adultos (el adolescente de 14 paga tarifa de adulto) + 1 menor. Envía por
mail todas las combinaciones de USD 500 o menos por persona (USD 2000 para los
4). Los parámetros se cambian en `CONFIG` dentro de `buscador.py`.

## Cómo busca (6 búsquedas por día, ≈ 180 por mes: no correrlo a mano)
- **Tramos**: pasajes solo ida para una fecha fija. Hay 38 tramos (19 fechas
  de ida y 19 de vuelta); se busca primero el de precio más viejo, así que cada
  uno se actualiza cada ~6 días. Las fechas que ya pasaron no se buscan. El
  precio más barato de cada tramo se guarda en `precios.json` (en GitHub, en la
  caché de Actions) y se combinan idas y vueltas que cumplen la estadía. Los
  precios de más de 10 días no se usan.
- **Radar** (Google Travel Explore): apagado, porque solo busca viajes de ~1 o
  ~2 semanas.
- **Mail**: lista todas las combinaciones de USD 500 o menos por persona, y
  solo se envía cuando aparece una nueva o una ya avisada baja de precio.

## Qué hay que conectar
1. **SerpApi** (datos de Google Flights): crear cuenta en https://serpapi.com y copiar la API key.
2. **Gmail**: activar verificación en 2 pasos y crear una *contraseña de aplicación*
   en https://myaccount.google.com/apppasswords.
3. **Secrets del repo** (Settings → Secrets and variables → Actions):
   `SERPAPI_KEY`, `SMTP_USER`, `SMTP_PASSWORD`, `ALERT_TO`.

## Probar
```bash
python buscador.py --demo --no-mail        # sin credenciales, precios de ejemplo
python buscador.py --no-mail               # búsqueda real de hoy (6 búsquedas)
python buscador.py --todas --no-mail       # todos los tramos (38 búsquedas)
python buscador.py --mail-prueba           # manda un mail aunque no haya ofertas
```
En GitHub: Actions → "Alerta de vuelos baratos" → *Run workflow* (se puede
tildar el mail de prueba o "buscar todos los tramos"). Cada corrida a mano gasta
6 búsquedas, o 38 con todos los tramos.
