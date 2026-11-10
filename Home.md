# A1

### Database seed script
### Service for measuring similarities between users using Euclidian distance
### REST API that gives recommendations for a user

## Flow
1. GET /api/v1/recommendations
2. Service looks up users with similar movies 
3. Resonds with movie recommendations 


## Flow details
1. Find candidates: use the inverted index to get the users who share movies with the target.
2. Score similarity: compute it for each candidate, drop anyone with too few shared movies, and keep the top k (e.g. 20–50).
3. Gather movies: collect every movie those neighbors rated that the target hasn’t seen.
4. Predict a rating for each of those movies with a weighted average over the neighbors who rated it:
$$\text{pred}(m) = \frac{\sum_{u} \text{sim}(x,u) \cdot r_{u,m}}{\sum_{u} \text{sim}(x,u)}$$
5. Filter: only keep movies that at least 2–3 neighbors rated, so one person’s opinion can’t decide it.
6. Rank and cut: sort by predicted rating, drop anything below a threshold (e.g. 3.5), and return the top N.