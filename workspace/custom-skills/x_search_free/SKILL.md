# X Search Free

## Pick the route

- Use discovery when the user asks what is being talked about, what is trending in an area, or wants topics picked up automatically. Start from two or three seed keywords that match the request.

- Use popular tweets when the user wants something like a recommended feed. Say plainly that it is not personalised, because a real For You timeline needs an X account.

- Use keyword search when the user names a concrete phrase. Try Japanese wording and a hashtag variant before concluding that a topic is quiet.

- Read the connector doc for exact commands, flags and limits before the first run in a conversation.

## Discover and narrow

- Run discovery with a window that matches the question. A day suits current topics and a few days suit slower hobby discussion.

- Read the discovered hashtags and terms as leads, not conclusions. Generic words and campaign spam can rank high, so check the representative posts before naming a topic.

- Follow one promising lead with a focused search when the first pass is noisy. Keep the seed word in the query so the topic stays on track.

- Verify the posts you will actually cite. Counts from the search index can lag, and bookmarks are a useful signal for guides and reference posts.

- Cross check a factual claim from a post against another source before presenting it as fact. A popular post is evidence that people are talking, not that the claim is true.

## Present the result

- Lead with the topics, then the few posts that prove each topic is real. Link each post by its author and give likes and bookmarks when they help the user judge it.

- Separate what is broadly trending from what only matches the seeds. A buzz trend match is stronger evidence of a wider topic than a seed search alone.

- State the coverage limit when it matters. This route reads a Japanese language index well and English only discussion poorly.

- Keep the report short enough to scan. Offer a deeper search on one topic instead of dumping every post found.

## Automatic pickup

- Use only-new mode for repeated checks so the same post is not reported twice.

- Schedule a recurring check only when the user asks for one, and agree the seeds, the cadence and where the report goes first. Keep the cadence modest because both sources are unofficial.

- Stay silent on a scheduled run that finds nothing new, unless the user asked for a report every time.

## Available connectors

- [X Search (free, no account)](~/workspace/custom-connectors/custom.x_search/CONNECTOR.md) for trends, popular tweets, keyword search, topic discovery and single post reads without an X account.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a post URL when they already found the thread. A direct read beats searching for it again.

- Suggest a paid third party search API or a browser login only when the topic lives mainly in English or needs a personalised timeline. Name the cost and the account requirement before setting either up.
