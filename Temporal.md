**What is it?**
Temporal is an open-source orchestration platform that helps you build and manage reliable, scalable, and long-running workflows in code.

Image there is a multi-step workflow.
Example:
1. Process payment
2. Confirm restaurant availability
3. Assign a delivery driver
4. Notify the customer
5. Retry failed steps (e.g if payment fails, retry 3 times)

If your server restarts or a step fails midway, you don't want to lose progress. That's where Temporal shines.

**What Temporal does?**
1. Keeps track of every step (called a workflow)
2. Automatically retires failed steps.
3. Maintains state, even if your app crashes.
4. Let's you write workflows in normal code - no need to manage queues, databases, or polling.

Questions
1. what if the worker crashes in between an activity, does it start from beginning or where it left of?

**Temporal Core concepts**
1. Concept
2. Workflow
3. Activity - a single unit of work
4. Worker - a process that runs workflows and activities. (TVA-external-worker).
5. Task queue - Queues where tasks wait for a worker to pick them up, if worker picks them up, the worker has to poll the queue.
6. Durability - Temporal saves progress so your app can crash, restart, and still continue.

**Temporal architecture**
1. Worker processes are operated by us (TVA-Worker-External)
2. When a workflow yields or encounters an error, the goal of Temporal is to bring the Workflow back to the exact same state it was in before the pause occurred. To make that possible, Temporal keeps the Event history. This is a complete, ordered log of everything that has already happened in a Workflow. Where does temporal store event history in?

Note: Workflow code must be deterministic to support replay. To handle non-deterministic operations like API calls, LLM/AI invocations, database queries, and other external interactions, put them in Activities. Activities execute outside the replay path and are automatically retried so they don't cause non-

---
- How does the json file get uploaded to s3? is there a direct upload from client, or we hit tva and tva then uploads the file to s3?
- What is `startToCloseTimeout`
- What is a `taskQueue`, `namespace` in temporal

---
# Activity
- An activity is a normal function or method that executes a single, well-defined action (either short or long running), which often involve interacting with the outside world, such as sending emails, making network requests, writing to a database etc.
- `startToCloseTimeout` - maximum time of a single activity attempt.
- If an activity fails, temporal automatically retires it based on your configuration.