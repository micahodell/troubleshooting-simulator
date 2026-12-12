# ZeroToSCADA Simulator

A troubleshooting trainer for people trying to get into SCADA. You get an alarm, chase it from the SCADA screen down to the PLC, fix the real problem, then go back and check that the alarm cleared. Think TryHackMe, but for industrial controls.

<!-- days:start -->Day 1 of building this<!-- days:end -->

## Who made what

The idea, the design and the way the project is structured are mine. So is every troubleshooting scenario. I'm writing those from faults I've actually seen, because that's the part a trainer lives or dies on.

The interface and the code were built with Claude (Anthropic), working from my design and my direction. I review what it gives me and decide what ships, but I didn't type every line myself.

Room 1 (P-101 Won't Start) is a simple example I'm using to build and test the engine. The real rooms come next.

## Where it's at

Early MVP. The monitor frame, the SCADA screen, the PLC screen and one example room work. The training content is what I'm writing now, so don't expect a finished course yet.

<!-- Screenshot or short GIF of Room 1 goes here -->

## Why I'm building it

I work in OT as a systems administrator. When I started learning SCADA seriously, I found plenty of material explaining what a tag is or what a PLC does, and almost nothing where you sit in front of something broken and have to work out why.

On a real job nobody gives you a lesson. Someone says "the pump won't start" and you get a few screens. The skill is knowing where to look and what to rule out. I wanted a place to practice that.

It's also the project behind my YouTube channel, ZeroToSCADA, where I'll walk through each room and explain how I'd think about it.

## How it works

Everything runs inside a computer monitor on your screen, with a small desktop dock at the bottom. Inside there are two screens and you switch between them the way you would at work.

The SCADA screen is where problems show up. It has alarms, a tag browser and gateway and device status. It looks like Ignition, but it's my own interface.

The PLC screen is where problems usually live. It shows ladder logic with live power flow, the I/O registers and basic network info.

Both screens read from the same simulated state. Fix something on the PLC and the SCADA screen reacts, the same way a real plant would.

A room goes like this:

1. You read a short report from an operator.
2. You see the symptom in SCADA.
3. You jump to the matching spot in the PLC.
4. You work out what's really wrong and fix that.
5. You go back to SCADA and confirm the alarm is gone.

Forcing an output to make the symptom disappear counts as a fail. The room tells you why.

## How rooms are written

Each room is one JSON file. The app has no scenario hardcoded in it. It just reads the file. A room lists the SCADA tags and alarms, the PLC registers and rungs, the network layout, whatever is broken at the start, the actions a player can take (including wrong ones), and the win condition.

Here's a trimmed piece of Room 1:

```json
{
  "room": { "id": "room-01-p101-wont-start", "title": "P-101 Won't Start" },
  "faults": [
    {
      "id": "valve_closed",
      "label": "Manual suction valve left closed after maintenance",
      "overrides": [ { "ref": "plc.suction_ls", "value": false } ],
      "resolvedBy": "open_suction_valve"
    }
  ],
  "win": {
    "all": [
      { "ref": "tag.p101_run_fb", "eq": true },
      { "ref": "alarm.p101_fail_start.active", "eq": false },
      { "ref": "flag.usedForce", "eq": false }
    ]
  }
}
```

The goal is that writing a new room never means touching app code.

## Getting the troubleshooting right

A trainer that teaches the wrong fix is worse than none. So I want people who work with these systems to look at each room before I call it done, and I'll credit them in the room's file.

I also want to ask people in the field what a beginner should be able to diagnose by the end of their first year. I'm one person with one set of experience, and that's not enough to decide what goes in.

## What's next

- Clean up the shared state and add tests
- Write the first batch of real rooms
- Network faults, like an IP or subnet mismatch
- Rooms where a tag looks healthy but is reading the wrong data
- Show reviewer credits at the end of each room
- Later on, more Ignition-specific work: gateway, OPC connections, scripting

## Running it

I'll fill this in once the build is completed.

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
# install and start commands go here
```

## Helping out

The most useful thing you can give me is knowledge, not code.

If you work in controls, SCADA or maintenance, you can review a room and tell me what a real plant would do differently, suggest a fault a newer person should know how to work through, or tell me what's missing. Please strip out any plant, company or process details that aren't yours to share. Open an issue for any of it.

If you write code, open an issue first so we can talk it through. Making the engine easier to test is a good place to start.

## Things to know

This is a training simulator. Don't use anything here as a guide for working on a live system, and follow your own site's procedures and lockout/tagout rules.

Everything in the rooms is made up. Please don't submit anything from a real facility.

Ignition is a trademark of Inductive Automation. This project isn't affiliated with them. The SCADA screen is my own interface, built for learning.

## About me

I'm Micah, an OT systems administrator. I'm building this in public while I learn and teach. If something here helps you, or a room is wrong, I'd like to hear about it.

YouTube: ZeroToSCADA [<!-- add link -->](https://www.youtube.com/@ZeroToSCADA)

## License

MIT. See [LICENSE](LICENSE).
