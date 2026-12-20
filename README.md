# P2: Multi-agent pathfinding for autonomous pallet lifters

A planning system that gives a fleet of autonomous pallet lifters routes through a transit warehouse so that they never collide, and plans new routes while the fleet is moving.

It was built in spring 2020 as the second-semester project (P2) at Aalborg University by a group of seven students.
This repository is Henrik Ginnerup's fork of the group's repository, [msan19/P2](https://github.com/msan19/P2), and is kept in sync with it.

![The web client: the transit warehouse as a graph, with 20 simulated pallet lifters](docs/media/web-client.png)

*The web client during a run.
Each square is a simulated pallet lifter: red has no route, yellow waits at the start of its route, green is following it.
Screenshot made by running the project as described below.*

## Why it is interesting

In a transit warehouse, pallets arrive and leave all day, and every move is an order with a start point, an end point and a time.
Planning one lifter's route is a shortest-path problem.
Planning twenty at once is not: two lifters must never be on the same spot at the same time, orders keep arriving, and a route must be fixed before the lifter sets off.

The project solves this as a running service:

- **Time-aware A\*.**
  Every node in the warehouse graph keeps a schedule of which lifter is there and when.
  A\* searches for the earliest arrival at each node that does not clash with those reservations, so a route can wait for another lifter instead of colliding with it.
- **Prioritised planning that keeps improving.**
  Orders are planned one after another in a priority order.
  Between incoming requests, the scheduler re-plans with a changed order: orders whose routes came out poorly are moved earlier, or one is moved at random, and the best complete plan found so far is kept.
- **Routes are locked just in time.**
  Shortly before an order is due, its route is taken from the best plan, reserved in the graph and published to subscribers such as the web client; until then it may still be improved.
  Orders that cannot be planned in time are postponed a few times and then reported as failed.

## Who built what

The group of seven built the system together; see the [contributors of msan19/P2](https://github.com/msan19/P2/graphs/contributors).
Henrik Ginnerup (HGinnerup) is the largest committer, with 369 of the repository's 1,294 commits.

From the history, his main parts are:

- the REST API of the planning system, specified in Swagger ([docs/API.yml](docs/API.yml)), and the request handler that serves it ([handler.ts](src/planningScheduler/classes/handler.ts));
- the shared WebSocket and web server layer the processes talk through ([webSocket.ts](src/shared/webSocket.ts), [webServer.ts](src/shared/webServer.ts));
- the planner's warehouse graph ([graph.ts](src/planningScheduler/classes/graph.ts));
- the simulated pallet lifter ([forklift.ts](src/forklifts/forklift.ts)), the order generator ([src/orderSpammer](src/orderSpammer)) and the benchmarker ([benchmarker/run.ts](benchmarker/run.ts)).

The route scheduler itself ([routeScheduler.ts](src/planningScheduler/routeScheduler.ts)) was written mainly by other members of the group.

## How it is built

TypeScript on Node.js, as five processes that talk over HTTP and WebSockets:

| Process | Folder | What it does |
| --- | --- | --- |
| Planning scheduler | [src/planningScheduler](src/planningScheduler) | The server (port 3000): holds the warehouse, orders and lifters, plans the routes and sends them out. |
| Black box | [src/blackBox](src/blackBox) | Stands in for the warehouse's own system: sends the warehouse layout to the planner. |
| Forklifts | [src/forklifts](src/forklifts) | Simulates 20 pallet lifters that connect to the planner and report their position and state. |
| Order spammer | [src/orderSpammer](src/orderSpammer) | Generates random orders to move pallets. |
| Web client | [src/webClient](src/webClient) | A web page (port 8080) that draws the warehouse and the lifters live with [sigma.js](http://sigmajs.org), and lets you add orders by hand. |

Shared types (graph, orders, routes, vectors) live in [src/shared](src/shared).
The unit tests use Mocha and Chai and cover the planner's data classes, the priority queue, the route scheduler and the order handling.

## Run it

It needs [Node.js](https://nodejs.org) and npm; the steps below were last checked with Node 26 in December 2026.

```sh
git clone https://github.com/HGinnerup/P2.git
cd P2
npm install --ignore-scripts
```

`--ignore-scripts` skips the project's own `install` script, which only re-installs the same tools and rewrites the versions in `package.json`.

Run the tests (160 pass):

```sh
npm run tests
```

Start the whole system: each process in its own terminal, in this order, from the repository root.

```sh
node -r ts-node/register src/planningScheduler/run.ts localhost 3000
node -r ts-node/register src/blackBox/run.ts localhost 3000
node -r ts-node/register src/forklifts/run.ts localhost 3000
node -r ts-node/register src/orderSpammer/run.ts localhost 3000
node -r ts-node/register src/webClient/run.ts localhost 8080 localhost 3000
```

Then open <http://localhost:8080>.
The lifters appear within a few seconds, and the order spammer sends a new order every 15 seconds.
In VS Code, the launch configuration *Launch entire project* starts the same five processes.

## Limits

- It is a student project and a simulation: there is no real hardware, and the warehouse layout is built into [src/blackBox/warehouse.ts](src/blackBox/warehouse.ts).
- Locked routes go to subscribers such as the web client, which moves the lifters along them; the simulated lifter processes register with the planner but do not drive the routes themselves.
- The web page expects the planner on `localhost:3000` and itself on `localhost:8080`; other ports need changes in [apiHandler.js](src/webClient/public/scripts/apiHandler.js) and [socketManager.js](src/webClient/public/scripts/socketManager.js).
- Orders with a deadline (an end time rather than a start time) are not planned.
- The benchmarker pins processes to CPU cores and runs only on Windows.
- The design notes in [docs](docs) are in Danish, as is the original week plan.

## More documentation

- [docs/API.md](docs/API.md) and [docs/API.yml](docs/API.yml): the planning system's API.
- [docs/PLANLÆGNINGSSYSTEM.md](docs/PLANLÆGNINGSSYSTEM.md), [docs/PALLELØFTER.md](docs/PALLELØFTER.md), [docs/BLACK_BOX.md](docs/BLACK_BOX.md), [docs/WEBINTERFACE.md](docs/WEBINTERFACE.md): design notes (Danish).
- [docs/media](docs/media): the domain model, use-case and class diagrams, and the collision cases.
