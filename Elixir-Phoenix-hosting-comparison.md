In this article, we will compare the  Platform as a service (PASS) service like Heroku, Gigalixir, Render, and Infrastructure as a service (IAAS) like AWS for hosting an Elixir/Phoenix application.

tl;dr: 

With a simple system, simple infrastructure, less maintenance effort Gigalixir will work.

With a complex infrastructure, security concern, more control, IASS like AWS will work.

## 1. Heroku

Heroku is a great platform, and Elixir performs well on it. However, some limitations was mentioned on [Phoenix Doc](https://hexdocs.pm/phoenix/heroku.html). We will bring it here again.

Connections are limited.

- Heroku limits the number of simultaneous connections as well as the duration of each connection. It is common to use Elixir for real-time apps which need lots of concurrent, persistent connections, and Phoenix is capable of handling over 2 million connections on a single server.

Distributed clustering is not possible.

- Heroku firewalls dynos off from one another. This means things like distributed Phoenix channels and distributed tasks will need to rely on something like Redis instead of Elixir's built-in distribution.

In-memory state such as those in Agents, GenServers, and ETS will be lost every 24 hours.

- Heroku restarts dynos every 24 hours regardless of whether the node is healthy.

The built-in Observer can't be used with Heroku.

- Heroku does allow for connection into your dyno, but you won't be able to use the observer to watch the state of your dyno.

Conclusion:

If you just get started, wanna deploy for a quick demonstration, or your app no need those features above, then Heroku is good enough.

For a production app that requires Elixir and BEAM advanced features, Heroku isn't a good platform for the Phoenix app because of its limitations.

## 2. Gigalixir

As described on [Gigalixir Docs](https://gigalixir.readthedocs.io/en/latest/intro.html), it's `a  fully-featured, production-stable platform-as-a-service built just for Elixir that saves you money and unlocks the full power of Elixir and Phoenix without forcing you to build production infrastructure or deal with maintenance and operations`.

Gigalixir supports multiple deployment strategies.

- Mix mode

- Elixir Release

- Distillery

Gigalixir supports many Elixir/BEAM advanced features (keep in mind that those features only work on Elixir Release or Distillery deployment strategy).

- Distributed clustering

- Hot upgrades

- Remote BEAM observer over SHH

- Remote console over SSH

Easy to trigger the deployment, similar to Heroku, just git push gigalixir master.

Easy to scale either vertical or horizontal for the app and also for the database.

Aside from that, Gigalixir also provide some features out of the box:

- SSL

- Custom domain

- Blue/Green deployment

Conclusion: 

As supporting many Elixir/BEAM advance features out of the box and the instance is never restarted, the in-memory state is persistent, plus an easy deployment flow, Gigalixir is an excellent choice to host an Elixir/Phoenix application.

Aside from that, there are also some limitations:

- Expensive ($5 for a 0.1 GB of memory per month)

- The database is a public database, so that allows any connection from everywhere.

- Didn't support addon, for example, ElasticSearch, Redis.

## 3. Render

Render supports Elixir with the Distributed clustering feature, but they [didn't allow SSH to the instance yet](https://feedback.render.com/features/p/ability-to-ssh-into-instances), which means we can't use `mix release remote` or `mix release observer` feature. Thus it's cheaper than Gigalixir, but with these limitations above, Render isn't suitable for a Production system as we something needs to access or checking the BEAM instance.

## 4. AWS

As an Infrastructure as a service (IAAS), it's more flexible than these Platform as a service (PASS) services above. You can do everything like

- Setup a private Database

- Running on distributed clustering

- ...

But that requires your effort to build and maintain the system.