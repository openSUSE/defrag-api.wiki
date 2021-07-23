
# Minutes, Friday, July 23 (Adrien)

All were present.



**Agreed to:**

- separate the work on bots from the work on the API

- focus on the API

- code as little as possible, reuse as much as possible

    - ex. keep using Jens' bots sync backend

- center authentication / login worflow on a single resource, openID



**Assigned these tasks:**

- Martin: querying, parsing response and interpreting/consuming from the openSUSE wikis

- Jens: querying, parsing the response and interpreting/consuming from the openSUSE bugzilla

- Adrien: elaborating a proposal for global notification on events, changes and activities, listening to status.opensuse.org and to "report" requests from users in an "admin" role

    - Adrien should re-use/PR to the Nemesis bot as it already notifies on changes to RSS feeds;

    - nice things to add: backlog, subscriptions, different output formats (JSON, RSS)

    - nice things to use: Reddis pub/sub features



**To do:**

- learn about storing "roles/badges" properties in openIDs, or if not appropriate, implementing a mapper pinning such properties onto openIDs

    - the map should be obviously queryable for any context to avoid depending on a specific platform

- talk to Fedora Mindshare or Onuralp about building awareness of changes in user activities that badges depend on

- ask Sasi about Fedocal, see whether the whole thing or just the backend will be used

    - implementing our own solution satisfying a wide accepted standards might be feasible, so that we can connect with Fedocal or just offload events management to it


