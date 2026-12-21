# Character and generation directions

## Model and continuity

Use the bundled original Founder sheet as the character reference for each generated plate. Use the cropped face, profile and expression references when the model accepts multiple inputs. Use that shot’s storyboard frame as the composition reference. The Founder is Vietnamese/East Asian, with the model sheet’s facial structure, dark straight brows, clean-shaven face, and black slicked-back hair in a compact high bun. Use the same white crew-neck with its small sail emblem, navy shorts and blue clogs from the supplied model when visible. Match the face and garments to the reference in both the stills and motion. Keep realistic color, natural skin tones, smooth facial shading and clean material detail. The white crew-neck is the chosen default for this ad.

Keep an identical desk, monitor camera-right and adjustable lamp behind the monitor through the night sequence. Hold the Founder’s screen-right eyeline in shots 01–05, except for his purposeful turn toward camera in shot 05. A daylight return to the same setup in shot 11 signals emotional relief. Render the loose manuscript proof as paper with abstract lines and keep interface text and captions as editable post overlays. The Founder does not speak on camera.

## Image-to-video base prompt

> Animate this single supplied shot frame as realistic color character footage with clean material detail, natural skin tones and restrained 35mm-style staging. Use the original Founder model sheet for the same face, topknot, lean proportions and costume. Preserve the exact camera side, desk and lamp direction. Match the model sheet’s smooth, naturalistic rendering and realistic anatomy. Keep the warm desk lamp and subtle cool monitor fill at night, and use soft natural daylight in shot 11. Keep facial structure, hairline, garment and props stable frame by frame. Keep text, captions and speech out of the generation. Hold the frame for potential edit handles and avoid morphing, artificial zooms, flicker, fixed text or logo drift. Follow the per-shot movement below.

| Shot | Add to base prompt | Assembly |
| --- | --- | --- |
| 01 | A few quiet keystrokes and a shallow breath. The gaze stays on the monitor. Locked medium-wide. | Keep a usable lower caption lane. |
| 02 | One blink, a tightening brow and a tiny jaw set. A very slow camera move in. | Choose a crop where the original face shape and topknot remain clear. |
| 03 | Minimal fingers on keys. Keep both screen window shapes steady and free of readable text. | Composite the cursor, selection and pasted block in post. |
| 04 | Shift two sheets slightly. Stop with one hand resting on the edge. Locked high angle. | Cut repeated takes against the same angle and swap stack states for the time jump. |
| 05 | Hands relax down and shoulders settle. The Founder glances toward lens without speaking. Subtle level push. | Transition to the real UI on voice. |
| 11 | The Founder reads one proof page and makes a small pen mark. End in stillness. | Keep the document loose. If hands drift, use a still plate and subtle camera move with the pen moment as a separate insert. |

Reframe the approved shots for vertical using scene-aware crops or regenerated composition. Use horizontal room only where it helps the action. Approve one clear face before producing all character clips, then compare the first and last frame of each clip with the original model sheet.


## Storyboard image prompt

The six Founder frames were created with built-in ImageGen. The supplied model sheet set the character’s likeness and color rendering. The earlier storyboard provided shot composition.

```text
Restyle the composition contact sheet (second input) into six cinematic COLOR frames for a BookAutoAI founder ad. First input is the definitive character AND visual rendering reference. Match its same realistic, smoothly shaded character rendering, natural skin tones and facial planes, clean studio-grade presentation, and restrained texture. The six frames should look like the exact model-sheet character stepped into a cinematic scene. Use naturalistic colored light and believable materials and anatomy. Avoid outlines, monochrome, cross-hatching, manga, pencil, halftones, painterly effects, stylized 3D caricature or prominent film grain.

Output one landscape 3:2 contact sheet on an exact 2-column by 3-row full-bleed matrix. Slices are x=0%,50%,100%, y=0%,33.33%,66.66%,100%, no gutters, no surrounding border, no annotation, no lettering. The images will be center cropped as 2.39:1 stills. Keep hair, hands and useful action inside the central 92% of each cell. Preserve the second reference's shot sizes, actions and camera side; update the render style and character likeness from the first reference.

Match the reference Founder: Vietnamese/East Asian adult male, long angular lower face with defined cheekbones and clean-shaven jaw, broad straight strong eyebrows, dark brown eyes, straight nose, slicked-back black hair with compact high topknot, lean athletic proportions, same clean white crewneck with small dark navy sail emblem on his left chest, navy shorts if visible. Same warm natural skin tone, realistic eye shapes and calm posture. Repeat the same actor and wardrobe exactly. The staging is the same desk, lamp, monitor and manuscript papers in all panels. Night shots 1–5 use a warm practical lamp and restrained slate-blue fill from the right. Shot 11 uses soft daylight. Clean face rendering must remain legible through the shadows.

Top-left shot 01: 35mm medium-wide; focused Founder at his desk on the left, looking screen right toward a monitor, hands at keyboard and loose pages in frame.
Top-right shot 02: 85mm emotional close-up; same angle, eyes looking right, slight brow tension and full topknot. Subtle cool screen bounce, warm fill.
Middle-left shot 03: 50mm over left shoulder, generic side-by-side windows with neutral abstract text lines on monitor on right, hands at keyboard.
Middle-right shot 04: high angle on the same desk as two hands align loose printed sheets with abstract text lines; monitor base on right, practical lamp.
Bottom-left shot 05: 50mm medium shot; same desk, Founder slightly turns toward lens with assured, neutral expression. More headroom and open shadow.
Bottom-right shot 11: 50mm medium side profile; same Founder and clothes in morning window light, quietly marking a loose proof sheet, small relaxed smile. No bound book. No other people.
```

## Demo covers

The four front-cover PNGs in [Demo Book Covers](../01%20References/Demo%20Book%20Covers) were generated using built-in ImageGen. They are 512 × 768 each, sized for the video demo. The two files labeled “Storyboard Composite” show where to stage the covers in shot 10. The selected cover in the storyboard is Evergreen Rings.

```text
Generate an original 2-by-2 production contact sheet of FOUR exceptionally polished mass-market nonfiction FRONT COVER DESIGNS for the same book, “FOCUS FOR BUSY PEOPLE” by “ALEX LANE”. One vertical 2:3 canvas, four precisely equal portrait 2:3 quadrants, full bleed, boundaries exactly at x 50% and y 50%. No gutter, margin or crease between cells. Each cover is a flat square-on digital book cover panel with perfect verticals, no perspective, no spine, no 3D mockup, no surrounding object, no shadows outside. This will be split mathematically into four images. Make the four quadrants visually distinct like separately art-directed top-tier contemporary productivity and psychology trade books. All must feel like real high-end independent cover designs. No copying any real published cover, logos, badges, endorsements, subtitles or other copy. Only exact title “FOCUS FOR BUSY PEOPLE” and author “ALEX LANE” in every panel. Legible at small sizes, visually dominant word FOCUS, expert kerning, generous optical margins, professional contrast.

Top left: dark evergreen and warm ivory typographic design. Oversized condensed ivory FOCUS at top, FOR BUSY PEOPLE under it. Central minimalist etched motif of several fine botanical-green concentric focus rings tightening to one warm gold point. Near-black evergreen background, matte and sophisticated, quiet and authoritative. ALEX LANE at bottom.
Top right: pale marigold and deep ink. Oversized clean geometric bold stacked typography in navy, FOCUS above FOR BUSY PEOPLE. A single navy line tangles then comes straight, a striking modernist graphic crossing the middle and lower part with ample breathing room. ALEX LANE at bottom, navy. Warm uncoated paper with barely visible texture.
Bottom left: midnight blue and off-white with a single cobalt-bright accent. White editorial uppercase stacked title FOCUS FOR BUSY PEOPLE. A disciplined grid of fine slate-blue dots fading to one striking bright cobalt square, metaphor for attention and prioritization. ALEX LANE at bottom. Clean technical precision and deep contrast.
Bottom right: warm ivory paper and vivid vermilion with deep charcoal typography. A large refined serif FOCUS, compact sans FOR BUSY PEOPLE, a bold vermilion circular aperture formed by four simple offset geometric segments in the middle, with carefully balanced negative space. ALEX LANE at bottom in charcoal. Sophisticated editorial art direction.

Exact visible title and author per panel, readable text, flat press-ready graphic design, no fake bestseller claims, no punctuation in the title.
```
