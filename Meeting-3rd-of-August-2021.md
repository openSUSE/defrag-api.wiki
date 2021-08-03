__Minutes, Friday, July 23 (Adrien)__

Jens, Adrien were present.

_Next meeting_: 3rd of September, 16:00 UTC+2

_Agreed to:_
- add profiling tests and add documentation for profiling
- add all missing unittests
- subclass pydandic.Basemodel to have free .json() and .dict()
- design the application to accomodate a subscribe-push model typically calling HTTP webhooks but mostly simple GET requests
    - GET requests should be handled appropriatedly to distinguish between user GETs and long-pollings from programs

_Assigned these tasks:_
- Jens:
    - rebase his PR branch onto dev to benefit from the Req class when doing requests
    - look into the Cache class and the corresponding tests which Adrien will have added by then
    - see if he can minimize the number of optional fields in his class constructors, to avoid having to test for these fields later in the application
- Adrien:
    - rewrite all tests he has removed for deprecation reasons
    - use less words when documenting
    - add profiling, and with it: see the cost centers in the application to determine what is better between: (a) everything sync and (b) everything async using thin wrappers around pottery primitives (RedisDeque, RedisDict)

_To do:_

Nothing apart from the above Tasks.