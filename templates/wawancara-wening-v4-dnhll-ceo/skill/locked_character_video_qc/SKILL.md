# Locked Character Video QC

## Know when to use this skill

- Use this skill only after video generation as a pre-release QC gate for locked-character episodic video where the user supplied locked character and product references and requires a pass before upload.

- Use `muse_video_prompt_skill` first for prompt templates, generation, multi-segment stitching and general frame verification, and keep its rule that lock-face is not promised during generation.

- Keep the user as the final judge on audio, lip-sync and dynamic continuity, and use this skill only to prepare measured evidence such as frame comparisons and pitch numbers for that judgment.

- Use `animated_short_film` first for end-to-end animated short film production from character sheets through story bible, keyframes, voiceover and assembly, and keep its aspect ratio lock and on-model rules.

- Apply this skill in addition to those pipelines only for sub-second first-frame comparison, product exactness at medium and close distance, and per-speaker pitch measurement, and do not use it to write prompts or promise lock-face.

## Lock the reference set

- Record the user-supplied locked reference in a series bible with a verbatim description of face, hair or head covering, garment, eyewear, bag and footwear.

- Save reference photos with plain ASCII file names and keep the bible beside them so every later episode uses the same source.

- Record each locked product with front and back reference images, exact title spelling, logo placement and any badge or text that must stay readable.

- Record voice locks for each speaker with expected pitch range, age impression and speaking order before generation starts.

- Note channel routing, text rules and exception scenes from the user instruction in the series notes and apply them exactly.

## Generate in segments and choose the source

- Split episodes into short segments that each carry one scene beat and one speaker turn where possible, following the stitching workflow of `muse_video_prompt_skill` when you use it.

- Generate a segment fresh with reference photos when frontal product text, a new character or a clean first frame matters most.

- Resume from the prior snapshot when scene continuity matters most and the locked product is not shown in a close frontal view.

- Describe the exact garment wrap, eyewear frame and product cover in the prompt and keep camera motion and character motion small.

- Add music, captions and overlays in editing when the generator cannot accept audio or when in-video text must stay exact.

## Run the pre-release QC gate

- Extract frames at t=0, 0.25, 0.5, 1 and 2 seconds and compare them side by side with the reference photos.

- Reject a take when the head covering wrap, face, eyewear or product changes in the first two seconds even if later frames look correct.

- Check product frames at medium distance and in close up for title spelling, logo, cover art and back cover text.

- Measure pitch per speaker window with a local script and compare the numbers with the locked range for that speaker in the bible.

- Present pitch numbers, frame comparisons and any mouth movement notes as evidence for the user final verification, and do not claim a definitive audio or lip-sync judgment from the agent alone.

- Check that no line is swallowed and that no silent gap breaks the segment, and flag any suspected mouth mismatch for the user to confirm.

- Check the final frame of every segment for character, product and prop continuity before stitching.

## Repair, record and release

- Reject a failed segment and regenerate it with a tighter prompt, smaller motion or a fresh source instead of uploading it.

- Record each rejection with the frame time, the failed lock and the repair that passed in the series notes.

- Upload only after every segment passes the gate and report any residual drift that remains in a passing take.

- Ask the user to confirm a borderline take when the reference itself is ambiguous instead of guessing.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a renderer with stronger character consistency when repeated takes fail the same lock.

- Reduce motion, lock the camera and shorten the segment when drift appears late in a take.

- Ask the user to confirm a borderline take when the reference itself is ambiguous instead of guessing.
