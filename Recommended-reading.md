## Recommended reading
### Security
#### Hashing algorithms
- [An Introduction to Cryptographic Hash Functions](http://www.dev-hq.net/posts/4--intro-to-cryptographic-hash-functions)
    - Very short intro.
    - Hashing functions, rainbow tables, salt
- [An Illustrated Guide to Cryptographic Hashes](http://www.unixwiz.net/techtips/iguide-crypto-hashes.html)
    - Brief explanation with command-line examples and diagrams.
    - Hashing passwords, digital signatures, collisions, collision resistance, weaknessess in SHA-1 and MD5.
- [Don’t Hash Secrets](https://benlog.com/2008/06/19/dont-hash-secrets/)
    - Hashing and salting.
        Why a hash on its own is not a good signature (you can easily get a hash of the original input with stuff added at the end).
        HMAC.
- [Hash Collisions and the Birthday Attack](https://www.hackthissite.org/articles/read/1066)
    - Hash collisions, birthday paradox, finding two passwords that hash to the same value (birthday attack).

#### Attacks
- [Length extension attack](https://en.wikipedia.org/wiki/Length_extension_attack)
- [Sybil attack](https://en.wikipedia.org/wiki/Sybil_attack)

#### SSL
- [OCSP stapling](https://en.wikipedia.org/wiki/OCSP_stapling)

### Blockchain
#### Ethereum
- [Ethereum White Paper](https://github.com/ethereum/wiki/wiki/White-Paper)
    - General explanation of the blockchain and comparison with Bitcoin.
- [Ethereum: A secure decentralised generalised transaction ledger](https://ethereum.github.io/yellowpaper/paper.pdf) (yellow paper)
    - Highly technical explanation of ethereum internals.
- [Ethereum Documentation](http://www.ethdocs.org/en/latest/)
    - User guide.
        Explains history, usage, existing clients, communities, etc.
- [Ropsten To Kovan To Rinkeby: Ethereum’s Testnet Troubles](https://www.ethnews.com/ropsten-to-kovan-to-rinkeby-ethereums-testnet-troubles)
    - Ethereum testnets, past and present: Morden, Ropsten, Kovan, Rinkeby.
- [Technical Introduction to Events and Logs in Ethereum](https://media.consensys.net/technical-introduction-to-events-and-logs-in-ethereum-a074d65dd61e)
    - Use cases for events: returning values from smart contracts, asynchronous triggers with data, cheaper form of storage.
    - Events and logs are the same mechanism, just on different levels of abstraction.
- [The Ethereum-blockchain size will not exceed 1TB anytime soon](https://dev.to/5chdn/the-ethereum-blockchain-size-will-not-exceed-1tb-anytime-soon-58a)
    - Pruning modes and sync modes in ethereum clients.
    - Analysis of disk space requirements in real conditions in various modes.

#### Golem
- [Golem Crowdfunding Whitepaper](https://golem.network/doc/Golemwhitepaper.pdf)
    - High level explanation of how system is meant to work in its various iterations.
- [Golem Architecture](https://blog.golemproject.net/golem-architecture-bfd75faa8ecc)
    - Short article explaining how golem will work.
- [A Probabilistic Nanopayment Scheme for Golem](http://www.golemproject.net/doc/GolemNanopayments.pdf)
    - Paper describing one of the proposed nanopayment systems for Golem (the one based on lottery).

### Programming
#### Django
- [Django documentation](https://docs.djangoproject.com/en/dev/)
- [Django Migrations and How to Manage Conflicts](https://www.algotech.solutions/blog/python/django-migrations-and-how-to-manage-conflicts/)
    - Conflicts between migrations and resolving them: merge, rollback+remigration, manual modification. Data migrations.
- [Understanding HTTP content negotiation](http://restlet.com/company/blog/2015/12/10/understanding-http-content-negotiation/)
    - How `Content-Type` and `Accept` headers should be used in communication over HTTP.

#### Python
- [CPython documentation](https://docs.python.org/dev/)
- [In Python, what is the purpose of `__slots__` and what are the cases one should avoid this?](https://stackoverflow.com/questions/472000/usage-of-slots/28059785#28059785)

##### asyncio & sockets
- [Socket programming HOWTO](https://docs.python.org/3/howto/sockets.html)
- (General, Optional) [Concurrency is not paralellism](https://vimeo.com/49718712)
- [AsyncIO for the Working Python Developer](https://hackernoon.com/asyncio-for-the-working-python-developer-5c468e6e2e8e)
- (Optional) [Introduction to `asyncio`](https://www.blog.pythonlibrary.org/2016/07/26/python-3-an-intro-to-asyncio/)
- [`asyncio` TCP client & server example](https://asyncio.readthedocs.io/en/latest/tcp_echo.html)
- [Unit Testing AsyncIO code](https://blog.miguelgrinberg.com/post/unit-testing-asyncio-code)
- [`pytest-asyncio`](https://pypi.org/project/pytest-asyncio/)
- [`pytest-asyncio` examples](https://github.com/pytest-dev/pytest-asyncio/blob/master/tests/test_simple.py)

### Linux and deployment
#### Linux
- [Myths about /dev/urandom](https://www.2uo.de/myths-about-urandom/)
    - Long explanation of the differences between `/dev/random` and `/dev/urandom`.
- [Extended File Attributes Rock!](http://www.linux-mag.com/id/8741/)
    - Tutorial that explains setting and reading extended file attributes in Linux.

#### Docker
- [Docker documentation](https://docs.docker.com/)
- [Memory inside Linux containers](https://fabiokung.com/2014/03/13/memory-inside-linux-containers/)
    - Explains why `free` and `top` do not report memory correctly in Docker containers and why Java applications always need to have explicit memory limits set.

#### Kubernetes
- Kubernetes docs
    - [Concepts](https://kubernetes.io/docs/concepts/)
    - [Tutorials](https://kubernetes.io/docs/tutorials/)
    - [Reference](https://kubernetes.io/docs/reference/)
- [Spinning Up Your First Kubernetes Cluster on GKE](https://deis.com/blog/2016/first-kubernetes-cluster-gke/)
    - Short tutorial with screenshots.
- [Kubernetes - Understanding Resources](http://www.noqcks.io/notes/2016/12/28/kubernetes-understanding-resources/)
    - Resource types (memory, CPU), setting resource limits, difference between `requests` and `limits`, namespace resource limits.
- [Kubernetes Ingress](https://medium.com/@cashisclay/kubernetes-ingress-82aa960f658e)
    - Short article with code examples.
    - Ingress vs `LoadBalancer`, ingress resources, Traefik.
- [The Differences Between Kubernetes and Openshift](https://medium.com/levvel-consulting/the-differences-between-kubernetes-and-openshift-ae778059a90e)
- [Google Cloud SQL vs Cloud DataStore vs BigTable vs BigQuery vs Spanner](https://weidongzhou.wordpress.com/2017/06/10/google-cloud-sql-vs-cloud-datastore-vs-bigtable-vs-bigquery-vs-spanner/)
- [Using Helm to deploy to Kubernetes](https://daemonza.github.io/2017/02/20/using-helm-to-deploy-to-kubernetes/)

#### Ansible
- [Ansible docs](https://docs.ansible.com)

#### Shell
- [Bash Hackers Wiki > Parameter expansion](http://wiki.bash-hackers.org/syntax/pe)
    - Reference with extensive examples.
    - Overview of all the syntax variants for referring to variables (`$var`, `${var}`, `${var#pattern}` and so on).
- [Why not use “which”? What to use then?](https://unix.stackexchange.com/questions/85249/why-not-use-which-what-to-use-then/85250#85250)
    - Use `command -v` or `type` instead.
    - History of `which`, how it works in various shells and its status today.
- [The #! magic, details about the shebang/hash-bang mechanism on various Unix flavours](https://www.in-ulm.de/~mascheck/various/shebang/)

### Make
- [GNU Make Manual (single page)](https://www.gnu.org/software/make/manual/make.html)
    - Extensive manual.
        Everything you need to know to use `Make`.
- [Rules of Makefiles](http://make.mad-scientist.net/papers/rules-of-makefiles/#rule3)
    - 6 rules of thumb for creating good `Makefile`s.
- [Recursive Make Considered Harmful](http://aegis.sourceforge.net/auug97.pdf)
    - Paper that explains why having a single global `Makefile` leads to a more maintainable build system than having a separate `Makefile` in each nested subdirectory.
- [Implementing non-recursive make](http://sites.e-advies.nl/nonrecursive-make.html)

#### NGINX
- [nginx documentation](https://nginx.org/en/docs/)
- [Using DNS for Service Discovery with NGINX and NGINX Plus](https://www.nginx.com/blog/dns-service-discovery-nginx-plus/)
    - DNS resolution in NGINX, `SRV` records.
    - Using DNS for service discovery, 5 methods, 2 usable only with NGINX Plus.
- [Yii 1.1: X-Sendfile - serve large static files efficiently from web applications ](http://www.yiiframework.com/wiki/129/x-sendfile-serve-large-static-files-efficiently-from-web-applications/)
    - Explains the mechanism behind `X-Accel-Redirect` header.
      Yii framework is used as an example but the same concepts apply with Django.
- [How to Serve Protected Content With Django (Without Bogging Down Your Application Server)](https://wellfire.co/learn/nginx-django-x-accel-redirects/)
    - Shows how to efficiently serve large files from Django by using `X-Accel-Redirect`.
    - NGINX and Django code examples.

#### Redis
- [Redis documentation](https://redis.io/documentation)
- [Redis’ reliable queue pattern](https://danielkokott.wordpress.com/2015/02/14/redis-reliable-queue-pattern/)
    - Using Redis as a reliable message queue, `BRPOPLPUSH`.