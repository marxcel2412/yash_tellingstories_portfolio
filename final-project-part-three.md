| [home page](https://marxcel2412.github.io/yash_tellingstories_portfolio/) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# The Two Lives of an Intelligent Building

*Final Project III · Carnegie Mellon University’s Intelligent Workplace*

[Follow the story](#what-makes-this-workplace-smart) · [See what to do next](#what-can-you-do-with-this-finding) · [Read the design reflection](#changes-made-since-part-ii)

[Open the companion Shorthand story](https://carnegiemellon.shorthandstories.com/the-two-lives-of-an-intelligent-building/index.html) · [Review the Part II storyboard and interview findings](final-project-part-two#interview-findings)

## What makes this workplace smart?

Imagine sitting in a classroom as the sun comes out. If daylight can keep the room bright, the electric lights can dim. Carnegie Mellon’s Intelligent Workplace, a research lab and workspace above Margaret Morrison Carnegie Hall, was designed to explore ideas like this using daylight, ventilation, and controls people can adjust where they work.

![Two diagrams show that when daylight brightens a room, the electric lights can dim.](assets/iw-part-ii-daylight-controls.svg)

*Concept illustration by Yash Shah with ChatGPT assistance. Design context from [the original Intelligent Workplace design study](https://doi.org/10.1016/S0926-5805(97)00019-8) and [CMU’s daylighting experiments](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf).*

## What would you expect after 6 p.m.?

I expected electricity demand to fall sharply after a typical workday. Before you scroll, imagine where the line would be at 8 p.m. compared with noon.

![The original sketch shows a sharp drop in weekday electricity demand in the evening.](assets/iw-sketch-01-daily-rhythm.png)

*Original storyboard sketch by Yash Shah. Values are illustrative.*

## What did the meter show?

**A typical 8 p.m. weekday reading was nearly the same as noon.** In the four months of records I analyzed, median weekday demand was **9.40 kW at noon** and **9.31 kW at 8 p.m.** A kilowatt (kW) measures how quickly equipment draws electricity.

![Weekday median electricity demand by hour, highlighting 9.40 kW at noon and 9.31 kW at 8 p.m.](assets/iw-part-ii-noon-evening.svg)

*Chart by Yash Shah with ChatGPT assistance. Source: [Intelligent Workplace hourly meter records, December 2017 to March 2018](data/IW_hourly_Dec2017_Mar2018.csv).*

Across valid weekday observations, the median was **9.26 kW during** the assumed 8 a.m. to 6 p.m. work window and **8.71 kW outside** it, about **6% lower**. I used the clock to define those windows. The records do not tell us who was in the space.

## What might still be running?

Look at the left edge of both plots. Even when the recorded lighting-related signal was near its lowest, the electricity meter often showed **around 8 to 9 kW**. Each dot represents one hour. Farther right means a higher lighting-related reading on the recorded scale.

![Weekday and weekend scatterplots show that electricity demand often remains around 8 to 9 kW near the low end of the lighting-related signal.](assets/iw-demand-lighting.png)

*Chart by Yash Shah with ChatGPT assistance. Source: [Intelligent Workplace hourly meter and building-system records](data/IW_hourly_Dec2017_Mar2018.csv).*

The signal’s meaning and units still need verification. The meter reports electrical demand for everything it serves together. Identifying those circuits or pieces of equipment is the next step toward explaining the evening readings.

## What can you do with this finding?

![Three steps for following up on evening demand: compare noon and evening readings, identify what the meter covers, then compare equipment schedules with the evening readings.](assets/iw-part-iii-evening-workflow.svg)

*Workflow illustration by Yash Shah with ChatGPT assistance. The noon and evening comparison comes from the [hourly meter records](data/IW_hourly_Dec2017_Mar2018.csv).*

- **If you use a campus workspace**, take the two readings to Facilities and ask: “Which equipment does this meter cover, and what was scheduled to run at 8 p.m.?”
- **If you operate a building**, confirm which circuits and equipment the meter serves. Compare the equipment schedules with multiple weekday evening readings. If the schedules and readings disagree, choose a system to investigate.
- **If you design workspaces**, plan separate measurements for lighting, ventilation, and plug loads so the operations team can see which systems respond when a room’s use changes.

[Find CMU Facilities Management Services](https://www.cmu.edu/fms/about/index.html)

## Changes made since Part II

Three classmates said the earlier explanation was too technical and asked for a familiar example and simpler charts. A reviewer familiar with the IW found the contrast between the expected drop and the measured weekday line effective. I kept that reveal and used the daylighting example to explain what “smart” can mean before asking readers to interpret the meter.

My instructor asked for a story that works without the in-class presentation, clearer calls to action, and visible image credits. I added a workflow that connects the measured pattern to a concrete follow-up. Campus users are the primary audience. Facilities staff and people designing workspaces get their own action at the end.

## Final thoughts

The noon and evening comparison gave me a more specific question than the one I started with. My next step would be to verify what the meter serves and review equipment schedules with the team responsible for the space. That would help distinguish systems that need to stay on from systems whose schedules are worth reviewing.

## References and AI acknowledgment

- [Cleaned hourly data](data/IW_hourly_Dec2017_Mar2018.csv) and [data preparation and quality checks](final-project-part-one#how-i-prepared-the-hourly-data).
- [Part II supporting charts and research notes](final-project-part-two#supporting-evidence).
- Carnegie Mellon University, [Center for Building Performance and Diagnostics](https://www.architecture.cmu.edu/cbpd).
- Hartkopf et al., [An integrated approach to design and engineering of intelligent buildings](https://doi.org/10.1016/S0926-5805(97)00019-8).
- Cochran et al., [Integrated Dynamic Skylight Solutions](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf).

I selected the case study, obtained permission to use the data, developed the original concepts, and collected reader feedback. I used ChatGPT to help analyze the hourly data, develop charts and the workflow illustration, and revise the story.

[Back to the portfolio](https://marxcel2412.github.io/yash_tellingstories_portfolio/)
