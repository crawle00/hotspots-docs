# AI features

## Semantic city spot search

### High Level:

Describe what you're looking for in your own words, such as “a quiet place to study.” Hotspots looks for places in the selected city that fit your request, even if their descriptions use different wording.

### How it works

The handler takes a free-text query and a set of candidate spots for a city. It encodes the query as one vector and each spot's name and description as another. Cosine similarity gives each query–spot pair a score. The handler ranks stronger matches first and applies a weak-match cutoff, so even the best candidate can be omitted if its score is too low.

Words such as `peaceful` and `quiet` can point in similar directions in Word2Vec. That lets a spot description contribute to a query match through related wording. TF-IDF gives weight to shared terms, so its score depends more directly on vocabulary overlap.

In the evaluation, the query “a peaceful desk where I can focus” retrieved both labeled study spots. The TF-IDF baseline returned no results for that query because the remaining query tokens did not appear in its spot vocabulary.

## Automatic spot tagging

### High Level:

Hotspots reads a spot's description and suggests categories that fit. For example, a description of a cafe that serves espresso and pastries might get a Food and Drink tag.

### How it works

The tagging handler encodes the spot text and compares it with an encoding of each predefined tag description. Each comparison gives a score for one spot–tag pair. The tag description supplies the vocabulary for that comparison, so changes to its wording can affect which spots receive the tag. The evaluated handler scored 12 candidate tags and could return up to three per spot.

Related categories can both score highly. In the evaluation, Starbucks received both `food-and-drink` and `nightlife`. The expected labels included only `food-and-drink`.

The Sprint 3 evaluation counted each returned tag separately. The handler recovered 22 of 25 expected tags and returned 14 extra tags, giving it 88.0% micro recall and 61.1% micro precision. The two measures capture how many expected labels the handler finds and how often its suggestions match the expected labels.

## Similar spots

### High Level:

When you find a spot you like, Hotspots can suggest other places with similar descriptions or categories. For example, a cafe with study tables might lead you to other places where you can sit and work.

### How it works

The recommendation handler uses the selected spot as its reference and removes that spot from the candidates before scoring. It compares the reference title and description with the title and description of each candidate, then boosts candidates that share tags with the reference. The text comparison captures similarities in descriptions, while the tag bonus adds a category signal. Because both signals affect the final score, they can change which spot appears first.

In one evaluation case, the reference was Western Sizzlin'. The AI ranked Freddy's first and TGI Fridays fourth. The TF-IDF baseline ranked TGI Fridays first. Both methods averaged 86.7% Recall@5 across the five similar-spot cases, even though their first results differed.

## Recommended for you

### High Level:

Hotspots uses your interests and bookmarked places to suggest other spots you might like. For example, if you're interested in outdoor dining and bookmark a restaurant with a patio, Hotspots can suggest other places to eat outside.

### How it works

Personalized recommendations take a member profile as the reference. A profile can contribute declared interests, bookmarks, or both. Candidate spot titles, descriptions, and tags provide the information used to match those signals. In the evaluated bookmark scenarios, the bookmarked spot could inform the ranking and was excluded from the returned candidates.

The evaluation covered three interests-only profiles and two profiles with both interests and one bookmark. The AI and TF-IDF each averaged 93.3% Recall@5 on those cases. The report leaves cold-start behavior, including popularity for new members, outside the measured scope.

## Model and scoring

The evaluated handlers used pretrained Google News Word2Vec (`word2vec-google-news-300`). Its vocabulary maps each known word to a fixed 300-dimensional vector. The encoder looks up each token, skips tokens outside the vocabulary, and averages the vectors it finds. It then scales the average to unit length. For two unit vectors, cosine similarity is their dot product. A higher score means their directions align more closely.

Averaging discards word order, which makes phrases with negation difficult to interpret. For example, `quiet` can influence both `a quiet cafe` and `a cafe that isn't quiet` in a similar direction. A query made entirely of out-of-vocabulary terms supplies no word vectors to average. Similarity scores are ranking signals, so a score of 0.8 gives no estimate of the probability that a result is relevant.

## Evaluation

In the Sprint 3 comparison, city spot search achieved 89.6% Recall@5 versus 72.9% for TF-IDF. Recall@5 measures the share of labeled relevant spots found in the first five results, averaged across evaluation cases.

These figures come from local fixture-based tests. The [AI evaluation report](AI-EVAL.md) includes the test cases' scope, metric definitions, baseline comparisons, and reproduction commands.
