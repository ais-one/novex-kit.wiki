- One database per service
  - each service is independent of other service
  - pick suitable DB for each service
  - single DB shared between services could be single point of failure...

- Data between services Sync / Async
  - Sync
    - Service calls other service/s
      - web of dependency
      - failure
      - slowest path
      - point of failures
  - Async
    - Event bus
      - not realtime
      - not easy to implement
      - dependency still

[call_&_chat_schema.csv](https://github.com/user-attachments/files/24877274/call_._chat_schema.csv)


[labels-2026-01-26.pdf](https://github.com/user-attachments/files/24877293/labels-2026-01-26.pdf)

<img src="https://github.com/user-attachments/assets/b61cc1ae-ec8a-440f-ac7f-4235ae067564" width="200" height="150" alt="Alt text for the image" />
