# ZeroToSCADA Simulator

**A hands-on troubleshooting trainer for people who want to get into SCADA and industrial automation.**

You get an alarm. Something in the plant isn't running. You open the SCADA screen, follow the trail down to the PLC, find the real cause, fix it, and go back to check that the alarm clears.

Think TryHackMe, but for OT.

> **Status:** early MVP, under active development. The monitor shell, the SCADA and PLC screens, and the first example room work. The real training content is still being written. See the [roadmap](#roadmap).

<!-- Add a screenshot or GIF here. A 20-second clip of Room 1 start to finish is worth more than any paragraph below. -->
<!-- ![Room 1 walkthrough](docs/room1.gif) -->

---

## Why I'm building this

I work in OT as a systems administrator. When I started trying to learn SCADA properly, I noticed a gap: there's plenty of material on *what* a tag or a PLC is, but very little where you can actually sit in front of a broken system and work out what's wrong.

In the field, nobody hands you a lesson. You get a vague complaint ("the pump won't start") and a few screens. The skill is knowing where to look and what to rule out. That's what I want this to teach.

I'm also building it for the [ZeroToSCADA](#) YouTube channel, where I'll walk through each room and explain the thinking behind it.

## How it works

The whole app lives inside a retro-modern computer monitor, with a simple desktop dock at the bottom. Inside the monitor there are two screens, and you move between them the way you would on a real job:

**1. The SCADA screen** (Ignition-style)
Where the problem shows up. You'll see alarms, a tag browser, and gateway and device status. This is where you start, and where you end up to confirm the fix.

**2. The PLC screen**
Where the problem usually lives. You get ladder logic with live power flow, I/O registers, and network and comms status. You trace the fault to its root cause and fix it here.

Both screens read from one shared simulation state, so they always agree. If you fix something in the PLC, the SCADA screen reacts, just like a real plant.

### A room, start to finish

1. You read a short briefing, the way an operator would report it.
2. You see the symptom in SCADA, for example a pump that ignores its start command.
3. You use "Trace to PLC" to jump to the matching register and rung.
4. You find what's actually wrong, such as an open permissive in the run rung.
5. You fix the root cause. Forcing outputs to make the symptom go away is the wrong answer, and the room tells you so.
6. You switch back to SCADA and confirm the alarm cleared.

## What you'll practice

- Following a SCADA alarm down to a PLC register
- Reading ladder logic and finding the contact that's blocking the output
- Telling a tag problem from a PLC problem from a network problem
- Basic OT networking faults, like IP and subnet mismatches
- Not forcing your way out of a problem

## How rooms are built

Every room is a single JSON file. The app doesn't hardcode any scenario; it just reads the file and runs it. A room defines:

- **SCADA tags and alarms**: what the operator sees
- **PLC registers and rungs**: what the controller is doing
- **Network layout**: which device lives at which IP
- **Faults**: what's broken at the start
- **Actions**: what the player can do about it, including wrong turns
- **A win condition**: how the room knows you actually fixed it

A trimmed example:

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

The full schema is in [`docs/room-schema.md`](docs/room-schema.md). It's built so that writing a new room doesn't mean touching any app code.

## Who made what

I want to be upfront about this.

**The concept, architecture and training content are mine.** I came up with the idea: a rooms-based trainer, the monitor frame, and the SCADA-to-PLC workflow. I decided how the app should be structured, and I'm writing every troubleshooting scenario myself based on how these systems actually fail.

**The interface and code were built with AI assistance.** I used [Claude](https://claude.ai) (by Anthropic) to turn my design and concept into the front-end and engine code. I direct it, review the results and decide what ships, but I didn't hand-write every line.

**The scenarios are not AI-generated.** That's the part that matters most for a training tool, and it's where I'm putting most of my effort.

**The first room is an example.** Room 1 (P-101 Won't Start) is a working example used to build and test the engine. It's a simple, common kind of fault. The rooms that follow will come from real problems.

## Validation and community input

A trainer is only worth using if the troubleshooting in it is correct. Here's how I'm handling that:

- **Professional review.** Every room should be reviewed by someone who works with these systems before it's marked as released. Reviewers are credited in the room's file and shown at the end of the room.
- **Asking the field what beginners need.** I'm one person with one set of experience. I want to ask people who work in OT, controls, integration and maintenance what a new person should be able to diagnose by the end of their first year, and use that to decide which rooms get built first.

If you work in this field and want to review a room or suggest one, see [Contributing](#contributing).

## Roadmap

- [x] Monitor shell, dock and screen switching
- [x] SCADA view (tag browser, alarms, gateway status)
- [x] PLC view (ladder power flow, I/O registers, network info)
- [x] Room engine reading from JSON
- [x] Room 1 as a working example
- [ ] Shared state store cleanup and tests
- [ ] First batch of real rooms, written from field experience
- [ ] Network faults (IP and subnet mismatch, link down)
- [ ] "Good quality, wrong data" style rooms (address mapping and scaling problems)
- [ ] Reviewer credits shown at the end of each room
- [ ] Room progress tracking
- [ ] Room list driven by community suggestions
- [ ] Later: more Ignition-specific troubleshooting (gateway, OPC connections, scripting)

## Run it locally

> Update this section once the build is final.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# install and start commands go here
```

Then open the local address it prints. Room files live in `rooms/`.

## Contributing

I'd love help, and the most useful kind is knowledge, not code.

**If you work in OT, controls, SCADA or maintenance:**
- **Review a room.** Check that the symptoms, the diagnosis and the fix are realistic. Tell me what a real plant would do differently.
- **Suggest a room.** Describe a fault you've seen that a newer person should know how to work through. Remove any plant, company or process details that aren't yours to share.
- **Tell me what's missing.** Open an issue and describe what a beginner should be able to do.

**If you write code:** open an issue first so we can talk about it. A good first area is making the engine easier to test.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the review checklist.

## Important notes

- **This is a training simulator, not a real control system.** Never use anything here as a guide for changing a live plant. Follow your own site's procedures, lockout/tagout and safety rules.
- **No real plant data.** Everything in the rooms is made up. Please don't submit anything from a real facility.
- **Not affiliated with Inductive Automation.** "Ignition" is a trademark of Inductive Automation. The SCADA screen here is an original, Ignition-style interface made for learning, and it isn't their software.

## About

I'm Micah, an OT systems administrator. I'm building this in the open while I learn and teach. If this helps you, or you think a room is wrong, I want to hear about it.

- YouTube: ZeroToSCADA <!-- add link -->
- LinkedIn: <!-- add link -->

## License

<!-- Choose one. MIT is a common choice for code. Consider a separate license for the room content if you want to control how the scenarios are reused. -->
