| [home page](https://marxcel2412.github.io/yash_tellingstories_portfolio/) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# The Lights Can Dim. What Does the Meter See?

*Final Project III · Carnegie Mellon University’s Intelligent Workplace*

<style>
.iw-triptych, .iw-pairs { display: grid; gap: 12px; margin: 16px 0; }
.iw-pairs { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.iw-triptych { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.iw-panel, .iw-total { border: 1px solid #b9ccce; border-radius: 10px; padding: 14px; color: #1c353d; background: #f3f7f6; }
.iw-panel p, .iw-total p { margin: 4px 0 0; }
.iw-room { position: relative; height: 126px; margin-bottom: 12px; border-radius: 6px; background: #e5ecea; overflow: hidden; }
.iw-window { position: absolute; top: 17px; left: 12%; width: 25%; height: 54px; border: 3px solid #536e76; background: #b5c6d0; }
.iw-window::before, .iw-window::after { content: ""; position: absolute; background: #536e76; }
.iw-window::before { inset: 0 calc(50% - 1px); }
.iw-window::after { inset: calc(50% - 1px) 0; }
.iw-light { position: absolute; left: 49%; right: 20%; top: 17px; height: 7px; border-radius: 4px; background: #8f641d; }
.iw-light::after { content: ""; position: absolute; inset: 7px -18% auto; height: 59px; background: #f5cb70; clip-path: polygon(21% 0, 79% 0, 100% 100%, 0 100%); }
.iw-desk { position: absolute; left: 40%; right: 13%; top: 76px; height: 32px; border: solid #385860; border-width: 6px 4px 0; }
.iw-desk::before { content: ""; position: absolute; bottom: 100%; left: 26%; width: 41%; height: 5px; border-radius: 3px; background: #fff; }
.iw-sunny .iw-window { background: #f5cb70; }
.iw-sunny .iw-light { background: #778b8e; }
.iw-sunny .iw-light::after { opacity: .16; }
.iw-sunny .iw-room::before { content: ""; position: absolute; inset: 0; background: #f5cb70; clip-path: polygon(35% 21%, 82% 64%, 49% 64%, 35% 50%); }
.iw-total { text-align: center; background: #dfeeea; }
.iw-total strong { display: block; }
.iw-meter-inputs { margin-bottom: 0; text-align: center; }
.iw-join { text-align: center; font-size: 1.35rem; line-height: 1.4; color: #345a60; }
.iw-answers { margin: 14px 0 22px; }
.iw-answers details { border-bottom: 1px solid #b9ccce; padding: 10px 0; }
.iw-answers summary { cursor: pointer; font-weight: 650; }
.iw-answers p { margin: 7px 0 3px; }
@media (max-width: 480px) { .iw-triptych .iw-panel { padding: 8px 5px; } .iw-pairs .iw-panel { padding: 10px; } }
</style>

## Start at a desk

You’re working at a desk when the sun comes out. The page in front of you is still easy to read, so the electric lights can dim. In a room with daylight-responsive lighting, a sensor can help the lights make that adjustment automatically.

<div class="iw-pairs" aria-label="Same desk under two daylight conditions">
  <div class="iw-panel">
    <div class="iw-room" aria-hidden="true"><span class="iw-window"></span><span class="iw-light"></span><span class="iw-desk"></span></div>
    <strong>Cloudy</strong>
    <p>The lights do more of the work.</p>
  </div>
  <div class="iw-panel iw-sunny">
    <div class="iw-room" aria-hidden="true"><span class="iw-window"></span><span class="iw-light"></span><span class="iw-desk"></span></div>
    <strong>Sunny</strong>
    <p>Daylight reaches the desk and the lights can dim.</p>
  </div>
</div>

*Concept illustration by Yash Shah with ChatGPT assistance. Both scenes illustrate how daylight-responsive lighting can work. They represent a design idea.*

Carnegie Mellon’s **Intelligent Workplace**, a research lab and workspace above Margaret Morrison Carnegie Hall, was built to explore how buildings can respond to changing conditions. CMU researchers used it to study how skylights and shades manage daylight. [Original design study](https://doi.org/10.1016/S0926-5805(97)00019-8) · [CMU daylighting experiments](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf)

## Zoom out to the meter

Think of roommates who share an electricity bill. The bill tells them how much electricity they used together. To figure out what one roommate used, they need a more specific reading. In the same way, a meter can add up the power drawn by several systems.

<div class="iw-triptych iw-meter-inputs">
  <div class="iw-panel"><strong>Lights</strong></div>
  <div class="iw-panel"><strong>Fans</strong></div>
  <div class="iw-panel"><strong>Plugged-in devices</strong></div>
</div>
<div class="iw-join" aria-hidden="true">↓</div>
<div class="iw-total">
  <strong>One shared meter reading</strong>
  <p>The power drawn by everything it serves, added together.</p>
</div>

*Meter diagram by Yash Shah with ChatGPT assistance. The equipment shown is an example. The IW meter’s actual coverage is still to be verified.*

## Noon and 8 p.m. looked almost the same

My first sketch predicted a steep drop after the workday. Instead, a typical weekday reading in the four months I studied was **9.40 kW at noon** and **9.31 kW at 8 p.m.** A kilowatt, or kW, measures how fast equipment is drawing electricity.

![Typical weekday electricity demand by hour. The two labeled points are 9.40 kW at noon and 9.31 kW at 8 p.m.](assets/iw-part-ii-noon-evening.svg)

*Chart by Yash Shah with ChatGPT assistance. Each point is the median for that clock hour across recorded weekdays, December 2017 to March 2018. [Download the hourly records](data/IW_hourly_Dec2017_Mar2018.csv).*

The two readings tell us the meter recorded almost the same total draw at both times. To explain what was running or test how the lighting responded to daylight, we need to look at the equipment behind that total.

## What would you check tomorrow?

<div class="iw-answers">
  <details>
    <summary>Ask for the circuit list</summary>
    <p>A circuit list or meter map shows which equipment contributes to the reading. Start here when you have one total and want to know what it includes.</p>
  </details>
  <details>
    <summary>Look at equipment schedules</summary>
    <p>Schedules show what was supposed to run at 8 p.m. For equipment the meter serves, compare those schedules with several evening readings.</p>
  </details>
  <details>
    <summary>Measure the lighting separately</summary>
    <p>A separate lighting reading, paired with a daylight or dimming record for the same room, would let you test whether the lighting draws less power as daylight increases.</p>
  </details>
</div>

**Start with one question for Facilities.** “Which circuits and equipment does the Intelligent Workplace meter serve? Is there a list or diagram I can see?” If you’re designing a workspace, plan where a future operator could measure lighting separately. [Find CMU Facilities Management Services](https://www.cmu.edu/fms/about/index.html)

## Explore the evidence

- [See the original prediction sketch](assets/iw-sketch-01-daily-rhythm.png). Its values are illustrative.
- [See the lighting comparison](final-project-part-two#2-compare-demand-with-a-lighting-related-reading). Near the low end of the recorded lighting-related signal, readings often stayed around 8–9 kW. The signal’s exact meaning and units need verification.
- [See the other analyses and data notes](final-project-part-two#supporting-evidence), including the weekday and weekend profiles and the month-by-month comparison.
- [Read the Part II Shorthand draft](https://carnegiemellon.shorthandstories.com/the-two-lives-of-an-intelligent-building/index.html).

## How reader feedback shaped Part III

Three classmates asked for a familiar comparison and a simpler path through the data. A reviewer familiar with the IW singled out the gap between the sketch and the measured profile and pointed to the readings near the low end of the lighting plot. I brought the room and the meter together before introducing the chart, then moved the scatterplot to the supporting evidence. The instructor’s feedback on the call to action led to the circuit-list question and the three checks readers can explore at their own pace. [Part II interview findings](final-project-part-two#interview-findings)

## Sources and AI acknowledgment

- [Hourly dataset](data/IW_hourly_Dec2017_Mar2018.csv) and [data preparation and quality checks](final-project-part-one#how-i-prepared-the-hourly-data).
- Carnegie Mellon University, [Center for Building Performance and Diagnostics](https://www.architecture.cmu.edu/cbpd).
- Hartkopf et al., [An integrated approach to design and engineering of intelligent buildings](https://doi.org/10.1016/S0926-5805(97)00019-8).
- Cochran et al., [Integrated Dynamic Skylight Solutions](https://www.aceee.org/wp-content/uploads/proceedings-1980-2020/2014/3-805.pdf).

I selected the case study, obtained permission to use the data, developed the original concepts, and collected reader feedback. I used ChatGPT to help analyze the hourly data, develop charts, and draft and implement the revised narrative, illustrations, and reader interaction.

[Back to the portfolio](https://marxcel2412.github.io/yash_tellingstories_portfolio/)
