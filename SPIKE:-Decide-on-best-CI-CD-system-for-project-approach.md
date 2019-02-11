Note: no 3rd party hosted solution has the ability to deal with private repos, therefore Ricool06/breathe will be the new place for the code, CI will push to the classroom repository after.

## Comparison Matrix 🏆💚💛🧡❤️
| Tool              | Ease of Use/Experience | Monorepo Support | ?  |
| ----------------- | ---------------------- | ---------------- | -- |
| Travis CI         | 💚                     | 🧡               | 🏆 |
| Shippable         | 💛                     | ❤️                |
| CircleCI          | 🧡                     | ❤️                |
| Gitlab CI         | 🧡                     | 🧡               |

Notes:
* I know that Travis CI provides helpful env vars like TRAVIS_COMMIT_RANGE to be able to parse in order to build and deploy changed projects only. It's not exactly first class support for monorepos but it's possible. Especially using their build matrix functionality.
* Shippable can parse .travis.yml which makes it easy to use. However it doesn't seem to offer much more than Travis CI.
* CircleCI is good, but free tier doesn't allow parallel builds, so that would really slow down monorepo builds, if not disable them altogether.
* Gitlab CI is fairly user friendly, and concurrency is unlimited, but the number of build minutes is limited. In one instance, their website says 50,000 minutes free but another says 2,000. If a build gets stuck, I don't want to have to switch to another CI system for the rest of the month so I'd rather play it safe than take on the unlikely but paralleling risk of this issue.

Others considered, but not for full comparison:
* CodeShip: 100 builds per month. Abysmal.
* Wercker: Site is atrocious, have to sign in to view any details apparently?
* Codefresh: 120 builds per month and 1 concurrent job.
* buddy.works: 120 executions per month.
* Semaphore CI: Only pay for what you use which is great, but the free tier only includes $20 of credit (1,300 build minutes) which means that a few stuck builds and I'll have to fork out money.

Continuous integration example with Travis CI monorepo: https://github.com/Ricool06/travis-monorepo