# Solar System · Node.js delivery lab

Explore a planet lookup from a browser request to a MongoDB query, then follow the same application through a container build. This repository uses Siddharth Barahalikar’s sample application to practice GitHub Actions, image publishing and reusable workflows.

## System design

~~~mermaid
flowchart LR
  Browser["Browser · app-controller.js"] -->|GET /| API["Express · port 3000"]
  Browser -->|POST /planet| API
  API -->|findOne by numeric id| M[Mongoose]
  M --> DB[(MongoDB planets)]
  Probe["Health checks"] -->|GET /live and /ready| API
~~~

[app.js](app.js) serves the front end and the API in the same process. A lookup sends a JSON body such as `{"id": 3}`. The response comes from the matching document in the `planets` collection.

| Endpoint | What it verifies |
| --- | --- |
| `GET /live` | Express can answer a request |
| `GET /ready` | The route responds with a fixed readiness value |
| `GET /os` | Hostname and environment as reported by the process |
| `POST /planet` | The request reaches MongoDB and can retrieve a matching document |

Both health endpoints can succeed while the database is unavailable. A seeded lookup is the better smoke test for the full request path.

## Run locally

Use Node.js, npm and a disposable MongoDB instance. The following example assumes a local database bound to loopback. For an authenticated instance, set `MONGO_USERNAME` and `MONGO_PASSWORD` in the shell. Keep credentials outside the project directory because Express serves files from that directory.

~~~sh
npm install
export MONGO_URI=mongodb://127.0.0.1:27017/solar_lab
npm start
~~~

Open [localhost:3000](http://localhost:3000/). In another terminal, create a sample record in that same local database and query it.

~~~sh
mongosh mongodb://127.0.0.1:27017/solar_lab --eval 'db.planets.updateOne({id:3},{$set:{name:"Earth",description:"Third planet from the Sun"}},{upsert:true})'
curl -s http://localhost:3000/live
curl -s -H 'Content-Type: application/json' -d '{"id":3}' http://localhost:3000/planet
~~~

Expect `"status":"live"` and a document containing `"name":"Earth"`. Stop the app before running `npm test` or `npm run coverage`, since the tests start their own server on port 3000. The [test suite](app-test.js) expects all eight planets with IDs 1 through 8 in order from Mercury to Neptune. The one-record example covers only Earth.

## Delivery workflow

~~~mermaid
flowchart TD
  Event["main or feature/* push, or manual run"] --> Test["Mocha and JUnit report"]
  Event --> Image["Build image and check /live"]
  Image --> Registries["Docker Hub and GHCR · commit SHA"]
  Registries --> Dev["Reusable development job"]
  Registries -->|main only| Prod["Production environment job"]
~~~

Read the [main workflow](.github/workflows/solar-system.yml), [reusable job](.github/workflows/reuse-deployment.yml) and [Dockerfile](Dockerfile) together. The image job runs independently of the tests. Several steps permit failure, and both deployment jobs prepare kubectl without applying a workload. Treat this as a lab. Before using the pattern for releases, require passing tests, check database readiness and verify the running image digest after rollout.

[Ahmmed Mohammed · Infrastructure portfolio](https://ahmmedmohammed.ca/)
