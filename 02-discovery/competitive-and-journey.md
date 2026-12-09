# Competitive Analysis & Journey Map (Module 2)

> **Module 2 · Lab 2, ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md`, part of your submission.
> Do the lab in the **Module 2 · Lab 2 Guide** (linked from the Module 2 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses
# Competitive Analysis & Journey Map (Module 2)

# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A frontline delivery driver who relies on RouteLogic to complete assigned deliveries and record delivery progress during everyday fleet operations.
- **Goal, what is this user ultimately trying to achieve?:** Complete and record deliveries quickly, accurately and reliably, without unnecessary administrative effort interrupting the delivery workflow.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** The driver must navigate three screens to mark a delivery as complete, even when standing outdoors in the rain holding a package. This unnecessary complexity has led the driver to bypass RouteLogic and text the dispatcher instead.

Evidence: UXR-01 and BUG-2055.
- **External tools, the outside platforms or tools the user is forced to use:** External text messaging used to communicate delivery completion directly to the dispatcher, bypassing RouteLogic's core delivery workflow. The specific messaging application is not identified in the research.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. The driver arrives at the delivery location and completes the physical delivery.
2. The driver bypasses RouteLogic's three-screen delivery completion process.
3. The driver sends a text message to the dispatcher confirming delivery.
4. The driver continues with the delivery route.
5. The dispatcher may need to reconcile the delivery status within RouteLogic.

This process is reconstructed from UXR-01 and BUG-2055. The subsequent record-keeping activities require validation.
- **Core frustration, the exact moment the process feels most “broken”:** A routine delivery confirmation requires the driver to navigate three screens whilst standing outdoors in the rain holding a package. The unnecessary administrative friction makes texting the dispatcher a more attractive alternative to completing the activity within RouteLogic.
- **The evidence, a specific quote or behavior from the research that proves this:** UXR-01, Diego, delivery driver:

"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."

BUG-2055 (High) corroborates the three-screen delivery completion process and identifies it as a leading frontline complaint driving off-platform workarounds.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [02-discovery/journey-map.html](https://tonycotgrave.github.io/pm-final-project/02-discovery/journey-map.html)
