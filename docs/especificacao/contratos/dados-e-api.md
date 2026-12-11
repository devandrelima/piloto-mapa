# Contrato canônico de dados, API e segurança

## Stack e modelos
PostgreSQL/Drizzle. Tudo pertence ao usuário autenticado. UUIDs, datas UTC em banco, exibição `America/Fortaleza`, BRL em **centavos inteiros**, distância `meters`, duração `seconds`.
- `users(id, username unique, password_hash, created_at)`; `sessions(id, user_id, token_hash, expires_at, revoked_at)`.
- `trips(id, user_id, title?, trip_date, origin{label,city,uf,lat?,lon?}, destination{...}, status, active_route_version?, started_at?, finished_at?, expenses_declared boolean, timestamps)`.
- `trip_items(id, trip_id, type person|parcel, person_name?, parcel_title?, parcel_description?, pickup{label,city,uf,lat?,lon?}, dropoff{...}, priority 1..5, price_cents>=0, status planned|picked_up|delivered|absent|cancelled, customer_id?, timestamps)`. Colunas normalizadas para locais no banco ou JSONB validado, mas DTO único abaixo.
- `customers(id, user_id, name, phone?)`; `favorite_places(id, customer_id, kind, label, city, uf, lat?,lon?)`.
- `route_versions(id, trip_id, version, status, distance_m?, duration_s?, geometry_geojson?, ordered_stops jsonb, warnings jsonb, calculated_at)`; cada parada possui `item_id`, `kind` pickup|dropoff, `sequence`, cidade, posição, prioridade.
- `stop_events(id, event_id unique, trip_id, item_id, kind pickup|dropoff, action complete|undo, actor_id, occurred_at, created_at)`.
- `expenses(id, trip_id, category, description?, amount_cents>=0, created_at)`.

## Contratos HTTP
Prefixo `/api/v1`. JSON `snake_case`; sucesso `{data:...}`; erro `{error:{code,message,details?}}`. Status 400/401/404/409/422/429/503. Todas as rotas verificam dono por `user_id`. Não revelar existência de IDs de terceiros.
| Método | Rota | Uso |
|---|---|---|
| POST | /auth/login | username/senha, cookie opaco |
| POST | /auth/logout | revogar sessão |
| GET | /auth/me | sessão atual |
| GET,POST | /trips | listar/criar |
| GET,PATCH | /trips/:id | detalhe/editar |
| GET,POST | /trips/:id/items | listar/criar pessoa ou carga |
| PATCH,DELETE | /trips/:id/items/:itemId | editar/cancelar |
| GET,POST | /customers | favoritos |
| GET,POST | /customers/:id/places | endereços frequentes |
| GET | /geocode/search?q= | opções cacheadas e limitadas |
| POST | /trips/:id/route/optimize | nova versão válida |
| GET | /trips/:id/route | versão atual |
| PATCH | /trips/:id/route/order | ordem manual validada |
| POST | /trips/:id/start | iniciar |
| POST | /trips/:id/stops/:itemId/:kind/complete | evento com `X-Idempotency-Key` UUID |
| POST | /trips/:id/finish | despesas ou `expenses_declared_zero` |
| GET | /trips/:id/summary | estimativa/custo/lucro |
| GET | /health | disponibilidade |

## DTOs, valores e validação
`location={label:string,city:string,uf:"RN"|string,lat?:number,lon?:number}`; WGS84 validado, lat -90..90, lon -180..180. `trip_item` tipo `person` exige person_name; `parcel` exige parcel_title e parcel_description. Prioridade padrão por tipo no servidor, 1..5; preço default 8000 centavos por item; sem preço negativo; preço editado não afeta outros itens. Posições ausentes salvam rascunho mas não formam rota real. Converter reais->centavos na borda UI, sem float em cálculos de somas.

## Segurança e concorrência
Seed inicial `BOOTSTRAP_USERNAME` + `BOOTSTRAP_PASSWORD` (somente env, jamais em Git). Hash Argon2id. Sessão de token opaco criptograficamente aleatório com hash no DB, cookie HttpOnly Secure em HTTPS, SameSite=Lax e revogação; rate limit no login; verificar Origin/CSRF em mutações cookie, CORS restrito. Zod no backend. Eventos offline idempotentes por `event_id` e chave; updates de rota/itens com versão para evitar concorrência. Logs sem PII e sem segredos. Testes: IDOR, csrf, senha errada, roundtrip centavos, cancelamento/versão, evento duplicado.
