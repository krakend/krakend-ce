<p align="center"><a href="https://www.krakend.io"><img src=".github/assets/banner.png" alt="KrakenD Community Edition: the open source API Gateway" width="100%" /></a></p>

# KrakenD Community Edition
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fkrakend%2Fkrakend-ce.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fkrakend%2Fkrakend-ce?ref=badge_shield)

KrakenD is a stateless, declarative API Gateway that routes, secures, aggregates and transforms traffic to your services from a single entry point. No database and no coordination between nodes: every instance runs on its own, so you scale by adding instances, with no single point of failure.

**KrakenD Community Edition** (or *KrakenD CE*) is the open source distribution of the [KrakenD API Gateway](https://www.krakend.io/open-source/), built on the [Lura Project](https://luraproject.org/) at the Linux Foundation. [KrakenD Enterprise](https://www.krakend.io/enterprise/) adds advanced security, governance and the [AI Gateway](https://www.krakend.io/ai-gateway/) for LLM, MCP and agent traffic.

[KrakenD Site](https://www.krakend.io/) | [Documentation](https://www.krakend.io/docs/overview/) | [Blog](https://www.krakend.io/blog/) | [LinkedIn](https://www.linkedin.com/company/krakend/) | [Downloads](https://www.krakend.io/download/)

## Benefits

- **Easy integration**: one binary and one configuration file.
- **Move to microservices** and Backend For Frontend implementations without changing your clients.
- **True linear scalability**: Thanks to its **stateless design**, every KrakenD node can operate independently in the cluster without any coordination or centralized persistence.
- **Low operational cost**: up to 80K req/sec on a single instance. Super low memory consumption with high traffic (usually under 50MB w/ +1000 concurrent). Fewer machines. Smaller machines. Lower budget.
- **Platform-agnostic**. Whether you work in a Cloud-native environment (e.g., Kubernetes) or self-hosted on-premises.
- **No vendor lock-in**: Reuse the best existing open-source and proprietary tools rather than having everything in the gateway (telemetry, identity providers, etc.)
- **API Lifecycle**: Using **GitOps** and **declarative configuration**.
- **Decouple clients** from existing services. Create new APIs without changing your existing API contracts.

## Technical features

- **Content aggregation**, composition, and filtering: Create views and mashups of aggregated content from your APIs.
- **Content Manipulation and format transformation**: Change responses, convert transparently from XML to JSON, and vice-versa.
- **Security**: Zero-trust policy, CORS, OAuth, JWT, HSTS, clickjacking protection, HPKP, MIME-Sniffing prevention, XSS protection...
- **Concurrent calls**: Serve content faster than consuming backends directly.
- **SSL** and  **HTTP2** ready
- **Throttling**: Limits of usage in the router and proxy layers
- **Multi-layer rate-limiting** for the end-user and between KrakenD and your services, including bursting, load balancing, and circuit breaker.
- **Telemetry** and dashboards of all sorts: Datadog, Zipkin, Jaeger, Prometheus, Grafana...
- **Extensible** with Lua scripts, Martian, or Google CEL spec.

See the [website](https://www.krakend.io) for more information.

## Download
KrakenD is [packaged and distributed in several formats](https://www.krakend.io/download/). You don't need to clone this repo to use KrakenD unless you want to tweak and build the binary yourself.

## Run
In its simplest form with the [official Docker image](https://hub.docker.com/_/krakend):

    docker run -it -p "8080:8080" krakend

Now see [http://localhost:8080/__health](http://localhost:8080/__health). The gateway is listening. Now *CTRL-C* and replace  `/etc/krakend/krakend.json` with your [first configuration](https://designer.krakend.io).

## Build
See the required Go version in the `Makefile`, and then:
```
make build
```

Or, if you don't have or don't want to install `go`, you can build it using the golang docker container:

```
make build_on_docker
```

## Forking and maintaining older versions
KrakenD CE is open source under the Apache 2.0 license. You are free to fork this repository, patch it, and build and distribute your own binaries.

Security fixes are released for the 3.x line and are not backported to 2.13, so the recommended path is to upgrade to the latest version. If your setup relies on Go plugins, read [why the Community Edition dropped plugin support](https://www.krakend.io/blog/dropping-plugins-support-on-community/) and the options available to replace them:

- **Compile your extensions in**: register your middleware or handlers directly in the source code and build your own binary. There is no version drift to worry about, and you can debug it with standard Go tools.
- **Lua scripting**: many plugin use cases can be expressed as [Lua scripts](https://www.krakend.io/docs/endpoints/lua/), which need no compilation.
- **KrakenD Enterprise**: still supports plugins, with toolchain support from the KrakenD team. See the [Enterprise Edition](https://www.krakend.io/enterprise/).

If you need more time before upgrading, you can keep a 2.x build up to date on your own:

1. Fork this repository and create a branch from the last 2.x tag (`git checkout -b release-2.13 v2.13.11`).
2. Apply the fixes you need, usually by bumping the affected dependencies in `go.mod`, and update `GOLANG_VERSION` in the `Makefile` when a Go release fixes a vulnerability.
3. Build with `make build` (or `make build_on_docker`) and run `make test`.

The GitHub Actions in this repository publish to KrakenD's own Docker Hub and package signing accounts. In a fork, adapt the image names, secrets and GPG key to your own, or build locally with the `Makefile`.


## License
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fkrakend%2Fkrakend-ce.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fkrakend%2Fkrakend-ce?ref=badge_large)
