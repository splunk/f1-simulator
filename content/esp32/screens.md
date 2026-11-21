---
title: "Screens and LED"
linkTitle: "Screens and LED"
weight: 10
type: "docs"
---

The dashboard has two views of the race, and a few screens for before and after it. Press **BOOT** on the board to switch views; on the T-Display-S3 the other button works too.

## Race dash {#race-dash}

![Race dash with rev lights, speed, gear, last lap, position, ERS and DRS](../images/hud.webp)

- **Rev lights** across the top: green, then red, then purple at the shift point.
- **Speed** and **RPM** on the left, **gear** in the centre.
- **Last lap**, **position** and **lap** on the right, with the **ERS** mode and **DRS** state below. The last lap is purple when it's the driver's best so far, green when slower, and white for the first lap or a lap that didn't count.
- **Throttle** and **brake** bars along the bottom.

## Lap timing {#lap-timing}

![Lap timing view with the current lap, last and best laps, and three sector times, with the current sector outlined](../images/timing.webp)

The lap timing view shows the current lap time, the last and best laps, and each completed sector. The sector being driven has a thin white outline, which disappears when the race ends.

| Colour | Meaning |
| --- | --- |
| Purple | Faster than this driver's best for that sector so far |
| Yellow | Not faster than that best |
| White | No comparison yet, or the lap is invalid |

Sector bests are this driver's own: the collector doesn't send other drivers' sectors. They reset when the next driver is made Ready, when the dash restarts, or when it stops receiving data.

## Before and after the race {#race-states}

When no data arrives for two seconds, the dash shows **NO DATA**. The card shows the **IP ADDRESS:UDP PORT** to enter in the collector, and the Wi-Fi network is below it with a green icon. The heading also shows the dashboard's software version.

![NO DATA screen with the board's address, its Wi-Fi network and the dashboard version](../images/waiting.webp)

While the board joins Wi-Fi, it shows **CONNECTING** with an orange icon. If joining fails, it shows **OFFLINE** with a red icon and keeps retrying; see [troubleshooting](/esp32/setup/#troubleshooting). If Wi-Fi drops for more than about three seconds, the board rejoins by itself and then puts back what it was showing.

When the driver crosses the line, the top row shows **AWAITING RESULT** until the game classifies the race. It then shows **RACE COMPLETE**, or **DNF – RACE ENDED** if the driver didn't finish. The result stays on screen until the operator selects **Ready** for the next driver. Both views then clear, and the dash shows NO DATA until the next race sends data.

{{< tabs >}}
{{< tab name="Awaiting result" >}}
![Race dash showing AWAITING RESULT in orange](../images/finishing.webp)
{{< /tab >}}
{{< tab name="Race complete" >}}
![Race dash showing RACE COMPLETE in green](../images/complete.webp)
{{< /tab >}}
{{< tab name="DNF" >}}
![Race dash showing DNF – RACE ENDED in red](../images/dnf.webp)
{{< /tab >}}
{{< /tabs >}}

The board stays on the view the driver chose. In the lap timing view, the result shows the final lap's sectors:

![Lap timing view showing RACE COMPLETE with the final lap's sector times](../images/complete-timing.webp)

## LED colours {#led}

The Waveshare boards' LED shows:

| When | LED |
| --- | --- |
| Waiting for data, connecting or offline | White |
| Race dash | The colour of the rightmost lit rev light |
| Lap timing | The colour of the latest completed sector |
| Awaiting result | Orange. The final sector's colour shows first for three seconds |
| Race complete | Green |
| DNF | Red |

The race result colours apply in both views.
