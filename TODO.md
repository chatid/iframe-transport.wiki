* Modularity
  - pull out UMD
  - Webpack build pipeline
  - single module per file
  - pull out utils

* Readiness handshake
  - Audit of current implementation
  - Does it make sense?
  - Use of domready necessary?

* Manager module
  - Implementation make sense?
  - How should services be instantiated to best handle async readiness considerations?

* Test coverage
  - Use karma
  - Possible to improve test definitions to encapsulate parent and child code?
    - Ideally, don't re-use same child code for every test
  - Coverage for all key modules:
    - Transport (parent and child)
    - Channel
    - Manager
    - Services
      - Storage
  - LocalStorage Events library
  - Sauce Labs: IE8+