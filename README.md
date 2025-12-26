## What is ERCF

ERCF = Enraged Rabbit Carrot Feeder. It's an open-source multi-material feeder that lets you print 4+ colors without a multi-head printer.

## Why I'm building this

**Because:** Single-color printing is boring. I want to make a 4-color calibration tower that shows off.

**Budget:** Want to do it for <$20 (because I'm not rich)

**Challenge:** Integrating it with Klipper means writing macros, servo control logic, safety checks. I've never done any of this.

## Current status

🚧 **Still planning** – Parts on order, haven't started assembly yet

| Component | Status | Notes |
|-----------|--------|-------|
| Frame kit | ✅ Ordered | $20 AliExpress |
| Motors | 🔄 Waiting | NEMA 17 steppers |
| Servo | ✅ Ordered | MG996R (metal gear) |
| Klipper macros | 🚧 Planning | Haven't written them yet |
| Safety interlocks | 🚧 Scary | Prevent crashes/fires |

## Why this is hard

1. **I've never written Klipper macros** – I know printer.cfg syntax, but macros are different
2. **Mechanical integration** – This isn't just software, I have to build hardware
3. **Safety** – If I mess up a macro, it could:
   - Break the servo
   - Jam the extruder
   - Damage the printer
4. **Servo calibration** – Finding exact angles for tool positions is tedious

## What I need to figure out

- How to control servo via GPIO from Klipper
- Filament load/unload sequences (timing, temperature)
- Tool change coordination (don't change while printing)
- Pressure advance tuning per material (each color might need different settings)
- Error recovery (what if tool change fails mid-print?)

## My rough plan

1. **Week 1-2:** Assemble hardware, test servo manually
2. **Week 3:** Write basic Klipper macros (T0, T1, T2, T3 tool changes)
3. **Week 4:** Test tool changes without printing
4. **Week 5:** Try a single-layer 4-color print
5. **Week 6+:** Debug failures and iterate

## If you've done this before

- How do you calibrate servo angles?
- What's the minimum time for a tool change?
- How did you handle pressure advance differences per material?
- Did you hit any major gotchas?

## Resources I'm using

- EnragedRabbitProject on GitHub (design)
- Klipper documentation (learning macros)
- Discord Klipper community (asking dumb questions)
- 
