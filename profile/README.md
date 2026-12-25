# AstralynLabs

Vedic astrology and Panchang APIs for developers, plus free astrology tools for everyone.

AstralynLabs builds sidereal (Vedic) astronomy and astrology computation: Panchang, muhurat, birth charts (Kundli), divisional charts, Vimshottari dasha and chart analysis. Every API response states the ayanamsa, ephemeris and day rule it was computed under, so a result can always be reproduced.

## Products

| Product | What it is |
| --- | --- |
| [AstralynLabs API](https://astralynlabs.com) | Vedic Astrology & Panchang REST API for developers. 17 APIs, 10,000 free calls/month. |
| [Pragyanic](https://pragyanic.com) | 58 free astrology, numerology, tarot, BaZi & I Ching calculators and guides in 17 languages. |
| [Panchang.cloud](https://panchang.cloud) | Free daily Aaj Ka Panchang (Tithi, Nakshatra, Rahu Kaal, Choghadiya) in English & Hindi. |
| [Astralyn.online](https://astralyn.online) | AI Vedic Astrology: free Kundli, 36-guna Kundli matching, and daily Rashifal. |

## For developers

- **[API documentation](https://astralynlabs.com/docs)**: guides and a reference for every endpoint. No account is needed to read it.
- **[Playground](https://astralynlabs.com/playground)**: try requests against the live API.
- **[OpenAPI 3.1 specification](https://api.astralynlabs.com/openapi.json)**: the machine-readable contract.
- **[openapi](https://github.com/astralynlabs/openapi)**: the OpenAPI spec plus a ready-to-import Postman collection.
- **[astrology-panchang-widgets](https://github.com/astralynlabs/astrology-panchang-widgets)**: standalone sample widgets and quickstarts (HTML/JS, React + TypeScript, a Node proxy, and Python).

### API at a glance

- Base URL: `https://api.astralynlabs.com`
- REST over HTTPS, JSON responses shaped as `{ data, meta }`
- Authentication: project API key in the `X-API-Key` header
- Every response carries a request id; billable responses carry your quota position in response headers
- Four ayanamsas: `LAHIRI` (default), `RAMAN`, `KRISHNAMURTI`, `FAGAN_BRADLEY`
- Signed webhooks (HMAC-SHA256) for Ekadashi, Purnima, Amavasya and Sankranti

```bash
curl -G "https://api.astralynlabs.com/api/v1/astronomy/panchang" \
  -H "X-API-Key: $ASTRALYNLABS_API_KEY" \
  --data-urlencode "date=2026-12-25" \
  --data-urlencode "latitude=18.5204" \
  --data-urlencode "longitude=73.8567" \
  --data-urlencode "timezone=Asia/Kolkata" \
  --data-urlencode "place=Pune"
```

### Access

The Free plan includes 10,000 calls/month across all APIs, with no card required. We are onboarding developer teams by invitation: [request access](https://astralynlabs.com/signup).

## Links

- Website: [astralynlabs.com](https://astralynlabs.com)
- Company: [AstralynLabs.org](https://astralynlabs.org)
