# X Algorithm Principles for Writers

Use this as a writer-facing interpretation of the public `xai-org/x-algorithm` repository (the open-sourced "For You" feed pipeline). It is not a feed-hacking recipe. The useful lesson is that distribution depends on candidate sourcing, predicted user actions, negative-feedback avoidance, and author diversity over time. Source: https://github.com/xai-org/x-algorithm — re-check the README if exact terminology matters.

## What the Public Repo Actually Describes

The repo lays out a sequential pipeline orchestrated by a service called **Home Mixer** (exposes a gRPC `ScoredPostsService`):

1. **Query Hydration**: fetch user context (engagement history, following list).
2. **Candidate Sourcing**: retrieve posts from three sources —
   - **Thunder**: in-memory store of *in-network* posts (accounts you follow).
   - **Phoenix**: ML retrieval that pulls *out-of-network* posts from a global corpus via similarity search. Since October 2026 it is also trained to surface posts people read all the way through.
   - **SimClusters**: community-cluster retrieval, a second out-of-network source (added to the repo in August 2026).
3. **Candidate Hydration**: enrich candidates with extra data.
4. **Pre-Scoring Filters**: drop ineligible content (see filter list below).
5. **Scoring**: a **Grok-based transformer** (ported from the Grok-1 release, adapted for recsys) predicts engagement probabilities per post.
6. **Score adjustments**: **Author Diversity** (each further post from the same author gets a decaying multiplier), an **Out-of-Network Discount** (non-followed authors, plus replies/reposts from followed ones, are multiplied below 1), and a **New-Author Boost** (low-impression authors are lifted toward a target position). A separate `VMRanker` service then reorders the result.
7. **Selection**: sort by score, take top K.
8. **Post-Selection Filters**: visibility filtering (a separate service that decides show / drop / interstitial from safety labels), conversation dedup.

Ranking and visibility are separate systems. A post that ranks well can still be dropped or put behind an interstitial by visibility labels. The account-level view of those labels is X's **Under the Hood** tool (`x.com/i/jf/under_the_hood`, piloting since August 2026). It also shows legal withholding by country.

### The score

```text
Final Score = Σ (weight_i × P(action_i))
```

Positive actions carry positive weights; negative actions carry negative weights that push the post down. The README groups the predicted heads like this (as of late 2026):

- **Engagement**: favorite, reply, repost, quote, share, share via DM, share via copy link
- **Clicks**: post, profile, link, photo expand, video open, quoted post
- **Attention**: video quality view, dwell, dwell time, click dwell time, video continuation seconds, profile visit seconds
- **Author**: follow author
- **Negative**: not interested, mute author, block author, report, not dwelled (the viewer scrolled past without stopping)

Two retrieval towers feed sourcing: a **user tower** encodes who the viewer is and what they engage with, a **candidate tower** encodes each post, and out-of-network reach is won when those two embeddings land close. Plain-language consequence: a post travels beyond your followers only when it clearly resembles the kind of thing its ideal reader already opens — vague, audience-less posts have nothing to match against.

### Candidate isolation (important for writers)

During inference, candidates **cannot attend to each other — only to the user context**. A post's score does not depend on which other posts are in the batch. Writer implication: **every post is scored on its own merit.** You cannot lean on a strong thread to drag a weak post 1 along; each tweet has to earn its own predicted actions.

### Not all actions weigh the same

Since the August 13, 2026 release, the repo publishes the weights themselves in `home-mixer/params/param.rs`, and X says cron scripts keep those defaults synced to the primary production values. The weights still move: values change over time, experiments run on a share of traffic, and per-user perturbation exists. Snapshot as of the 2026-12-04 commit, rounded (re-read `param.rs` before quoting any figure):

| Action | Weight | Action | Weight |
|---|---:|---|---:|
| share via copy link | 20 | share (generic) | 2.1 |
| reply | 5 (+15 boost, see below) | repost | 1 |
| quote | 5 | like | 0.71 |
| share via DM | 5 | click | 0.27 |
| follow author | 4 | open link | 0.2 |
| profile click | 0 | dwell | 0.05 (plus continuous dwell-time heads) |
| report | −234 | mute author | −58.8 |
| not interested | −55.7 | block author | −31.2 |

**Read the weights correctly.** A weight multiplies *this viewer's predicted probability* of an action. It does not multiply raw counts. X's code comments call out the misreading directly: "one report cancels 468 likes" is wrong. Report carries a large weight because its base rate is more than 1000× rarer than a like, so without a big multiplier the prediction would never move the ranking. The repo also says coordinated mass-reporting mostly affects recommendations for users similar to the reporters, and only actions on posts served in the Home Timeline count. Directly navigating to a post (for example from a group chat) has no ranking impact.

**Mutual-follow boost (shipped July 2026).** Original posts from an author the viewer mutually follows get +15 added to the reply weight (5 → 20, four times the base). Replies and reposts don't get the boost. `docs/BIDIRECTIONAL_BOOST_CHANGE.md` walks through the rollout.

**Superseded:** the 2023 `the-algorithm-ml` figures (e.g. "reply the author engages with = 75") came from a different, older model. Cite them only as history.

Writer translation:

- **Private sharing is the heaviest positive signal.** Copy-link share is the single largest positive weight (20); DM share ties reply and quote (5). Ask "who would send this to one specific person?" A useful reference, a sharp diagnosis, or a thing someone's teammate needs to see.
- **Conversation still beats applause.** Reply and quote are each about 7× a like. Write posts that people can honestly answer.
- **Real mutual relationships compound.** The boost only applies to original posts from mutuals, so genuine two-way follows in your niche raise reply weight on your posts. Never suggest follow-for-follow schemes, which are inauthentic and invite negative feedback.
- **Profile clicks currently carry no direct weight.** Earn the follow instead (weight 4) with a point of view people want more of.
- **Negative signals are a tax on fit, not a count.** Not-interested and mute are the realistic risks for normal accounts. They come from showing the post to the wrong reader or wearing them out, so keep the audience sharp and don't repeat yourself.

## Mental Model

Collapse the pipeline into four things a writer can actually influence:

1. **Sourcing**: in-network reach comes from followers (Thunder); out-of-network reach is earned when the post looks similar to things a viewer already engages with (Phoenix). Clear topic identity helps both.
2. **Predicted positive actions**: the score is a weighted sum of `P(action)`; write deliberately for the actions your post can plausibly earn.
3. **Negative feedback**: `not_interested`, `block`, `mute`, `report` carry negative weight. Avoiding these is as valuable as earning likes.
4. **Survival through filters**: freshness, dedup, already-seen/served, muted keywords, and safety filters can quietly remove a post regardless of quality.

Writing cannot control the whole system. It can improve the content's odds by making the right reader understand, care, and act without feeling tricked.

## Writer-Controlled Levers

### 1. Relevance

Help the model and the reader understand who the post is for.

Use:

- Specific audience labels: "solo founder", "B2B SaaS PMM", "AI app builder"
- Specific situations: "before launch", "after churn spikes", "when demos are not converting"
- Recognizable vocabulary from the community

Avoid:

- Generic advice that could apply to anyone
- Hashtag stuffing as a substitute for clear subject matter
- Switching topics so often the account has no recognizable surface area

### 2. Dwell

The repo predicts both whether a viewer dwells and *how long*. October 2026 updates improved time-spent prediction and trained retrieval on read-to-completion. So a post that people finish travels further than one they skim, and `not_dwelled` (scrolled past) is a small negative. For copy, dwell comes from readable density and a payoff worth reaching the end for.

Use:

- A first line that creates tension or a concrete promise
- Short paragraphs
- Sequenced reveals
- Examples after claims
- Lists only when each item adds information

Avoid:

- Long setup before the point
- Dense blocks
- Vague motivational phrasing
- Threads where post 1 overpromises and the body underdelivers

### 3. Positive Actions

The scorer predicts a fixed set of actions, each with its own weight. Design each post for the actions it can plausibly earn, mapped to the exact repo signals.

| Desired action | Repo signal | Write for |
|---|---|---|
| Reply | `P(reply)` | A question with context, tradeoff, or lived experience. |
| Repost | `P(repost)` | A useful frame the reader wants their audience to see. |
| Quote | `P(quote)` | A strong claim with room for agreement, dissent, or extension. |
| Like | `P(favorite)` | A clean, true, resonant line. |
| Share (DM / copy link) | `share_via_dm`, `share_via_copy_link`, `share` | Something worth sending to one specific person privately. Currently the heaviest positive weights. |
| Profile click | `profile_click` (weight 0 in the late-2026 snapshot) | Not worth designing for by itself. Treat it as the path to a follow. |
| Follow | `P(follow_author)` | A recognizable point of view repeated across related topics. |
| Click / open link | `click`, `open_link` | Native value first, link second. Opening a link has a small *positive* weight. The repo contains no explicit link penalty, but a link-only post still earns little reply/share/dwell. |
| Dwell | `P(dwell)` | Readable density that rewards stopping (see Dwell above). |
| Media expand / view | `P(photo_expand)`, `P(video_view)` | Media that is worth opening for proof or demo, not decoration. |
| Bookmark | not a weighted action in the repo (a `bookmark_count` field is hydrated on candidates, but no bookmark weight exists); the live Posts API exposes `bookmark_count` as its own metric, separate from `like_count`/`repost_count` | Reference-shaped copy the reader wants to find later: numbered breakdowns, frameworks, concrete before/after figures. Live sampling (2026-07) on high-reach accounts shows posts with a numbered comparison or a specific figure routinely pull bookmark counts several times higher than same-account posts that are pure observation/humor, even at similar or lower like counts. |

### 4. Negative Feedback

The scorer predicts `P(not_interested)`, `P(block_author)`, `P(mute_author)`, and `P(report)`, each with a **negative weight** that directly subtracts from the score. A post can get attention and still train the system that many viewers dislike it.

Common copy risks:

- Rage bait without substance
- Claims that sound fake or inflated
- Repeated self-promotion
- Misleading hooks
- Polarizing language outside the user's brand
- Excessive posting of near-duplicates
- Sensitive claims without support

### 5. Variety

The repo includes an **`Author Diversity Scorer`** that attenuates repeated scores from the same author, plus `PreviouslySeenPostsFilter` and `PreviouslyServedPostsFilter` that remove posts a viewer has already encountered, and `DropDuplicatesFilter` / `RetweetDeduplicationFilter` / `DedupConversationFilter` that strip near-duplicates. Writer implication: posting the same angle repeatedly competes against your own earlier posts and gets attenuated. Vary formats and angles.

Rotate:

- Observation
- Story
- Mini-framework
- Build-in-public note
- Product lesson
- Customer insight
- Quote-tweet analysis
- Reply that adds expertise
- Offer or launch post

### 6. Freshness and Timing

The pipeline's pre-scoring **`AgeFilter`** drops posts older than **48 hours** from For You, so a post's ranking window is about two days. Two other filters matter to writers. **`OONRetweetReplyFilter`** means your replies and reposts are not recommended in For You to people who don't follow you, so out-of-network reach comes from original posts. **`NewUserMinEngagementFilter`** means a brand-new account's out-of-network posts need some engagement first. Note also a **`MutedKeywordFilter`** — words a viewer muted remove your post for that viewer regardless of quality, so avoid gratuitous trigger words. Timing is not a substitute for quality. Use timing as a distribution assist:

- Post when the intended audience is likely to be active.
- Avoid dropping a high-effort thread when you cannot reply for the first stretch.
- For launches, schedule supporting posts before and after the main announcement.
- Do not overfit to universal "best times"; audience behavior matters more.

### 7. Media and Native Value

The public scorer includes media-adjacent actions such as expansion and video view signals. Use media when it makes the idea easier to inspect:

- screenshots for proof
- diagrams for frameworks
- short clips for demos
- carousels when a thread would be visually easier

Do not add visuals as decoration. A weak idea with an image is still a weak idea.

## Audit Checklist

Score each from 1-5:

| Check | Question |
|---|---|
| Audience fit | Is the reader unmistakable? |
| First line | Would the target reader stop scrolling? |
| Payoff | Does the post reward attention quickly? |
| Evidence | Is there proof, mechanism, example, or honest limitation? |
| Action path | Is one likely action clear: reply, repost, quote, follow, click? |
| Trust | Does anything feel inflated, manipulative, or unsupported? |
| Account fit | Does this strengthen the account's long-term topic identity? |
| Format fit | Would text, image, video, poll, or thread carry this idea best? |

Rewrite the weakest area first.
