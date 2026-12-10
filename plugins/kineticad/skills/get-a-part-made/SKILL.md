---
name: get-a-part-made
description: Get a physical part CNC machined and delivered in the US. Use when the user wants a part they designed (a STEP or .stp file, a CadQuery model, a bracket, mount, plate, housing or enclosure) made, manufactured, machined or ordered, asks what it costs to machine, or wants you to design a part and have it made. Uses the KinetiCAD tools (build_part, view_part, price_part, request_order).
---

# Get a part made with KinetiCAD

KinetiCAD gets custom parts CNC machined by a partner machine shop in the US. Checking and pricing a part are free and need no account. An order request takes no payment.

## Steps

1. **Get the part into KinetiCAD.**
   - A STEP file on disk (.step or .stp, one part, up to 8 MB): upload it over HTTP and keep the `part_id` from the response.
     ```sh
     curl -sS -F file=@part.step -F name="Mounting plate" https://get.kineticad.ai/api/agent/parts
     ```
   - A part you design: write it as CadQuery code (millimeters, one closed solid, the result in `result`) and call `build_part`.
   - Several parts in an assembly: send each part on its own.
2. **Check it.** Read the measured size and the warnings, and call `view_part` if a feature needs a closer look. Give the user the `see_in_3d` link so they can turn the part themselves.
3. **Price it.** Call `price_part` with the material and the quantity. Materials: `aluminum-6061`, `aluminum-7075`, `steel-1045`, `stainless-304`, `acetal`. If the status is `planning`, call again after `retry_after_seconds`. Show the unit price, the cost lines and the delivery date.
4. **Order only after a clear yes.** Ask the user for a name, an email and a US shipping address, then call `request_order`. Put threads, tight features and finishes in `notes` (for example: "M5 threads in the 4 corner holes; 22 mm bore is a bearing press fit"), because a STEP file doesn't carry them.
5. **Say what happens next.** KinetiCAD emails the user within 1 business day with the confirmed price and delivery date. The user pays only after agreeing.

## Limits

- CNC milled and turned parts, 1 to 1,000 pieces, up to 1,000 mm long. US shipping only.
- No sheet metal, castings or 3D printing. No firearm parts, export-controlled (ITAR) work, or parts that need a certificate of conformance.

Full guide: https://kineticad.ai/agents.md
