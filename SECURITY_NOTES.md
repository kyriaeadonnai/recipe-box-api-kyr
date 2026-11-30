30Nov26 — Anonymous access baseline

- GET /recipes → 200, anonymous requester can list all recipes and see full recipe details.
- PATCH /recipes/1 → 200, anonymous requester can change a recipe’s title; verified with follow-up GET.
- DELETE /recipes/1 → 204, anonymous requester can delete a recipe; follow-up GET returns 404 ("recipe not found").
