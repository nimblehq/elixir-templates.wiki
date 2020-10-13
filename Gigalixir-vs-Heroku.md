[Comparison between Gigalixir and Heroku](https://gigalixir.readthedocs.io/en/latest/tiers-pricing.html#gigalixir-vs-heroku-feature-comparison)

## Paid Plan

| #   |      Gigalixir      |  Heroku |
|----------|:--------------|:------|
| Pros | Easy to deploy | Easy to deploy |
| | Support deploy with mix mode, release | Support deploy with mix mode, release |
| | Fully-featured, production-stable platform-as-a-service built just for Elixir |  |
| | Distributed clustering |  |
| | Remote console |  |
| | Remote observer |  |
| | Hot upgrades |  |
| | Support Blue-Green deploy out of the box |  |
| Cons | Doesn't provide integration app for example Redis | [Heroku limitations](https://hexdocs.pm/phoenix/heroku.html#limitations) |
| | [Data on disk is lost on restart](https://gigalixir.readthedocs.io/en/latest/disk.html) | Data on disk is lost on restart |

### Summary 
In terms of the Paid Plan, as Heroku doesn't support the Elixir app well cause of their infrastructure behind that, so Gigalixir is a good choice as their support many BEAM features out of the box like clustering, hot upgrade,...

But Gigalixir doesn't provide Redis so in case our app needs to use Redis, we have to create the Redis instance from another PASS service and connect to that from Gigalixir app or incase the app requires more security or complicate infrastructure, then we need to go with AWS or GCP.
 

## Free Plan

| #   |      Gigalixir      |  Heroku |
|----------|:--------------|:------|
| Pros | Has free plan | Has free plan |
| | Easy to deploy | Easy to deploy |
| | Support deploy with mix mode, release | Support deploy with mix mode, release |
| | Free app never get sleep | Has many integration apps |
| | | 500MB Ram on Free app |
| | | Free database allows 20 connections and 10.000 rows |
| Cros | 300MB For Free app   |   Dyno sleeping |
| | Free database only allows 2 connections |  |
| | Need to re-deploy the app every month to keep the app alive|  |

### Summary 
In terms of Free Plan, which doesn't require high performance or some advance Erlang features like Distributed clustering, prefer to use Heroku as we don't need to re-deploy the app every month