# Separate Pack(s)

pack(identity) was intended as complete identity management, but as it grows it's become obvious
that there are some things that might be best done in packs that work with pack(identity), but are
separate.

Additionally, as I've gotten excited about pack(identity), I've identified a number of similar almost weblog-ish
packs that could be done. Those are listed below the sep. packs on this page.


## It might be best to make a separate pack that does 

 * profile management - keeping track of a bunch of partially public data and allowing the user to update
 * gravatars - move the gravatar/svg-atar functionality to here
 * allows profile image upload
 * display names - separate from user names
 * gamification rating system like Stack Overflow
 * and other user management not strictly related to identity.
 * GDPR compliance / first time popup
 * All this should cooperate with hCard and microformats. See issue #2 and #3, and design phase should look for standards for all these.
 * Legal check expert system
 * API management - issue/delete keys, deal with OAuth, handle JWT tokens. [Primer on the various forms](https://zapier.com/engineering/apikey-oauth-jwt/)

# other web design patterns

Far down the road, pack(identity) could become one of a family of packs that work together

 * more general identity - profiles, display name, gravatar, gamification rating
 * auto generated CRUD similar to Rails scaffold
 * 'flash' pattern from rails, where the previous page's 'flash' is available
 * Hasura like 'watch this thing' against a knowledgebase
 * Site wide maintainence mode - ability to turn on 'sorry, we're down'
 * blog - similar to Raivo's blog core (maybe just integrate blog-core)
 * CMS
 * store
 * map roi
 * graph creation tool.
 * threading, up/down voting, moderators, tagging, rate-limits, quote-replying, retweeting, crossposting.
 * naughty word filtering - more general than just usernames
 * sentiment analysis to keep hate off site
 * anti-spam/anti-griefing assistance
 * customizable window - moodle like draggable content

