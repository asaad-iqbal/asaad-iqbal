<a href="https://asaadiqbal.com/"><img src="img/header.svg" width="100%" alt="Asaad Iqbal, AI engineer. I build software that reads documents, edits pictures, holds conversations, plans routes, moves data and runs systems."></a>

I am an AI engineer with six years of Python, and Infrastructure Lead at Optikka. I work remotely from Islamabad, Pakistan, and I am open to freelance and part-time work.

**[asaadiqbal.com](https://asaadiqbal.com/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/asaadiqbal)** &nbsp;·&nbsp; **[Write to me](https://asaadiqbal.com/#contact)**

## Code you can run

My own projects, written new with open or made-up data and built with an AI coding assistant. Three of them run in your browser.

<a href="https://asaad-iqbal.github.io/van-route-planner/"><img align="left" width="400" src="img/code-van-route-planner.webp" alt="The demo: a rider does not fit, one change is tried and the new plan is shown on a map."></a>

### [Van route planner](https://asaad-iqbal.github.io/van-route-planner/)

Plans shared vans for riders with fixed times. When a rider does not fit, it says why, how sure it is, and which small change would help.

**Measured:** On 300 tiny cases with a known best answer, it served as many riders as possible in all 300.

**[Try it](https://asaad-iqbal.github.io/van-route-planner/)** &nbsp;·&nbsp; **[Read the code](https://github.com/asaad-iqbal/van-route-planner)**

<br clear="all">

<a href="https://asaad-iqbal.github.io/pdf-table-reader/"><img align="left" width="400" src="img/code-pdf-table-reader.webp" alt="The demo: a manual page with boxes over its tables; choosing a cell shows where it came from."></a>

### [PDF table reader](https://asaad-iqbal.github.io/pdf-table-reader/)

Reads the tables in a PDF as data, shows where on the page each cell came from, and marks the cells it doubts. You can open your own PDF; it stays in your browser.

**Measured:** On 16 public web pages, 65% of the cells it read were right. A common tool, pdfplumber with its default settings, got 32%.

**[Try it](https://asaad-iqbal.github.io/pdf-table-reader/)** &nbsp;·&nbsp; **[Read the code](https://github.com/asaad-iqbal/pdf-table-reader)**

<br clear="all">

<a href="https://asaad-iqbal.github.io/booking-assistant/"><img align="left" width="400" src="img/code-booking-assistant.webp" alt="The demo: a sentence is typed, its words are underlined and a booking ticket fills in."></a>

### [Booking assistant](https://asaad-iqbal.github.io/booking-assistant/)

Books a van ride from an everyday sentence. It shows what each word was used for, asks about words it cannot use, and books only after a yes. The demo uses fixed rules, not an AI model.

**Measured:** On 90 new conversations, 55 were right from start to end and 4 rides were booked wrongly. The page shows where it fails.

**[Try it](https://asaad-iqbal.github.io/booking-assistant/)** &nbsp;·&nbsp; **[Read the code](https://github.com/asaad-iqbal/booking-assistant)**

<br clear="all">

<a href="https://github.com/asaad-iqbal/transit-trip-planner"><img align="left" width="400" src="img/code-transit-trip-planner.webp" alt="A bus trip across Luxembourg City with one change, on a map with the steps beside it."></a>

### [Transit trip planner](https://github.com/asaad-iqbal/transit-trip-planner)

Finds the bus and train trip that arrives first, on the open timetable of Luxembourg. It runs on your computer with one command.

**Measured:** On 200 random trips, half were answered in under 30 milliseconds, walking and map included.

**[Read the code](https://github.com/asaad-iqbal/transit-trip-planner)**

<br clear="all">


## Projects on my website

Click a picture. Each project has its own page with a small example you can try yourself.

<a href="https://asaadiqbal.com/projects/finding-people/"><img align="left" width="400" src="img/finding-people.webp" alt="Moving scene from the project page: Finding people and faces in pictures"></a>

### [Finding people and faces in pictures](https://asaadiqbal.com/projects/finding-people/)

Marks people, faces and the main subject in a picture, so a design can place text and pictures around them.

**My part:** Designed the service and wrote most of it. It grew from a teammate’s first version, and has been live since May 2026.

<sub>Optikka, 2026. Python, PyTorch, YOLO, OpenCV, AWS Lambda</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/image-engine/"><img align="left" width="400" src="img/image-engine.webp" alt="Moving scene from the project page: Image engine on shared GPU machines"></a>

### [Image engine on shared GPU machines](https://asaadiqbal.com/projects/image-engine/)

Runs large batches of photos through chains of AI steps, on GPU machines that switch on when there is work.

**My part:** Designed the service that runs public vision models without new code. Designed the shared machines with a teammate, and wrote all of their code.

<sub>Optikka, since 2025. Python, FastAPI, PyTorch, Docker, AWS</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/pdf-tables/"><img align="left" width="400" src="img/pdf-tables.webp" alt="Moving scene from the project page: Tables and drawings from PDFs"></a>

### [Tables and drawings from PDFs](https://asaadiqbal.com/projects/pdf-tables/)

Finds tables and drawings in long PDF manuals, and turns the tables into data an AI assistant can search.

**My part:** Wrote the first prototype alone, then built most of this part of Code Buddy’s assistant.

<sub>Code Buddy (freelance), 2025. Python, DocLayout-YOLO, OpenCV, Claude, Pinecone</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/booking-assistant/"><img align="left" width="400" src="img/booking-assistant.webp" alt="Moving scene from the project page: Booking assistant by phone, text and chat"></a>

### [Booking assistant by phone, text and chat](https://asaadiqbal.com/projects/booking-assistant/)

Lets a rider ask for a ride in everyday words, and books it.

**My part:** Wrote the first working tools that book real trips from spoken addresses. Real riders used the assistant.

<sub>SHARE Mobility, 2024. Python, FastAPI, OpenAI, MySQL, Google Places</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/van-routing/"><img align="left" width="400" src="img/van-routing.webp" alt="Moving scene from the project page: Van routing engine"></a>

### [Van routing engine](https://asaadiqbal.com/projects/van-routing/)

Decides which shared van picks up each rider, in what order and at what time.

**My part:** Made a team’s engine explain why a ride did not fit, and was its main developer from August 2023.

<sub>SHARE Mobility, 2022 to 2025. Python, AWS Lambda, OSRM, Google Maps, pytest</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/cloud-setup/"><img align="left" width="400" src="img/cloud-setup.webp" alt="Moving scene from the project page: Cloud setup for an AI image product"></a>

### [Cloud setup for an AI image product](https://asaadiqbal.com/projects/cloud-setup/)

Code that describes servers, databases and access rules, for testing and for live use.

**My part:** Wrote the cloud code for shared GPU machines. Took over the setup in December 2026 and ran most of its releases.

<sub>Optikka, since 2026. Terraform, CDKTF, Python, AWS</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/ride-reporting/"><img align="left" width="400" src="img/ride-reporting.webp" alt="Moving scene from the project page: Reporting for a shared-ride company"></a>

### [Reporting for a shared-ride company](https://asaadiqbal.com/projects/ride-reporting/)

Turns ride data, public prices and wages into reports and maps.

**My part:** Wrote the wage and fuel price collectors and report queries, and was the main developer of the warehouse jobs for a time.

<sub>SHARE Mobility, 2022 to 2024. Python, SQL, AWS Glue, Matillion, Redshift</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/commute-simulation/"><img align="left" width="400" src="img/commute-simulation.webp" alt="Moving scene from the project page: Commute simulation for employers"></a>

### [Commute simulation for employers](https://asaadiqbal.com/projects/commute-simulation/)

Shows an employer what shared vans could look like for its staff, with routes, estimated savings and census maps.

**My part:** Wrote the code that moved it to PostgreSQL, and was its main developer from March to July 2022.

<sub>SHARE Mobility, 2022 to 2024. Python, Flask, PostgreSQL, AWS Lambda, OSRM</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/trip-planner/"><img align="left" width="400" src="img/trip-planner.webp" alt="Moving scene from the project page: Bus and train trip planner"></a>

### [Bus and train trip planner](https://asaadiqbal.com/projects/trip-planner/)

Turns public timetables into a network, and finds a trip from A to B with walking at both ends.

**My part:** Wrote most of the trip search, and most of the program that loads the timetables.

<sub>SHARE Mobility, 2022 to 2023. Python, FastAPI, GraphQL, Amazon Neptune, OSRM</sub>

<br clear="all">

<a href="https://asaadiqbal.com/projects/crave-nature-shop/"><img align="left" width="400" src="img/crave-nature-shop.webp" alt="Moving scene from the project page: Crave Nature online shop"></a>

### [Crave Nature online shop](https://asaadiqbal.com/projects/crave-nature-shop/)

The shop of a health-focused food brand, with a bundle builder, cart offers and product pages filled from data.

**My part:** Co-founded the brand, and built the shop on Shopify with AI coding agents.

<sub>Crave Nature, 2025 to 2026. Shopify, Liquid, JavaScript, Node.js, GraphQL</sub>

<br clear="all">

## More work

**Pictures**

- [Web app for image production](https://asaadiqbal.com/projects/image-web-app/): users upload photos, run image jobs and approve the results.
- [Brand and template services](https://asaadiqbal.com/projects/brand-template-services/): keep brands and design templates, fill them with content and render the pictures.

**Conversations**

- [Chat assistant for an image platform](https://asaadiqbal.com/projects/platform-chat-assistant/): helps users find templates and start image orders by asking in plain words.

**Routes**

- [Trip planner from open data](https://asaadiqbal.com/projects/trip-planner/#own): plans public transport trips in Luxembourg from open timetables, and draws them on a map.

**Data**

- [Activity log and cost tracking](https://asaadiqbal.com/projects/activity-log/): records who did what, answers questions about it, and adds up what computing and AI calls cost.
- [Day planner for billing staff](https://asaadiqbal.com/projects/billing-day-planner/): services designed to share out the day’s medical billing work by rules.
- [Account manager productivity](https://asaadiqbal.com/projects/account-manager-productivity/): scores billing work by how hard it was, and by whether the claim was paid, denied or rejected.
- [Wage and fuel price collectors](https://asaadiqbal.com/projects/ride-reporting/#places): gather hourly pay and fuel prices, and match them to small census areas for maps.

**Systems**

- [Rider app](https://asaadiqbal.com/projects/rider-app/): a team’s mobile and web app to find, book, follow and rate shared rides.
- [Dispatcher website and its upgrade](https://asaadiqbal.com/projects/dispatcher-website/): a large website for running rides, and a team upgrade from Angular 6 to 18.
- [Safety guard for AI coding tools](https://asaadiqbal.com/projects/safety-guard/): helps stop AI coding tools from showing passwords while they work.

**AI models**

- [Coding problems that test AI models](https://asaadiqbal.com/projects/coding-problems/): Python problems with hidden tests, to see how well AI models write code.
- [Questions about real code](https://asaadiqbal.com/projects/code-questions/): each answer must be proven from the right version of a real project’s code.
- [Training examples for AI models](https://asaadiqbal.com/projects/training-examples/): examples that teach an AI model to follow instructions, and which tool to use when.
- [Browser tests for an AI benchmark](https://asaadiqbal.com/projects/benchmark-browser-tests/): automated tests that decide whether an AI model really solved a software task.

All 42 projects are on [asaadiqbal.com](https://asaadiqbal.com/).

## Where is the code of these projects?

Most of it belongs to the companies I built it for, so it is not on GitHub. The project pages show how each one works, what I did and what the team did. Their examples use made-up data.
