# Animiva animation guide

For Claude and anyone else who creates or edits an Animiva animation. Follow it unless the teacher asks for something else. If a rule and the teacher's wish conflict, do what the teacher wants and say in one sentence what it may cost.

**The main idea: keep the scene calm and simple, and let the one thing being taught stand out.** Soft colors everywhere would hide the lesson. Bright colors everywhere would hide it too.

Each rule shows how sure we are: **[strong]** many studies agree, **[some]** few or small studies, **[standard]** web accessibility rule (WCAG), **[ours]** Animiva's own choice, not tested by research.

## Before you start

1. Write the one idea of each step. If a step has two ideas, make two steps. [strong]
2. List what must be on screen to understand it. Leave out everything else, even if it is pretty or interesting. [strong]
3. Decide the one thing that each step highlights. [strong]

## Color

- Use a white or very light background, and quiet colors for the scene and for characters. [some]
- Give the taught thing the strongest color on screen, and make it differ clearly from everything around it. This contrast helps learning more than color alone. [some]
- Use 1 highlight color and at most 3 other main colors. One color keeps one meaning through the whole lesson. [ours]
- Do not go pale: colors that are too light lose children's attention and are hard to tell from the background. [some]
- Contrast against the background: at least 4.5:1 for words, 3:1 for large words and for lines and shapes that carry meaning. Pure decoration may be softer. [standard]
- Never let color be the only sign. Add a label, a shape or a position. [standard]
- In Animiva, use the roles `main`, `support`, `highlight` and `muted`. Do not invent colors.

## Layout

- Put a label on or next to the thing it names. No separate legend. [strong]
- Show words and the matching motion at the same moment. [strong]
- Keep one main picture. Keep it in the same place from step to step, so that only the lesson changes. [ours]
- Leave empty space around the picture. Remove boxes, shadows, textures and frames that explain nothing. [strong]
- Hide what is not needed yet, and show it when its step comes. [strong]

## Typography

- One clear sans-serif font, two weights. No font is best for every child, so do not chase special fonts. [some]
- Large words, more so for the youngest. In Animiva, keep words at 30 units or more on the 1600-unit canvas, which is about 2% of the width. [some: larger helped grade 2, but not grade 5; the number is ours]
- Short lines, about 20 to 40 letters. [some]
- A heading of 2 to 5 words, then 1 to 3 short sentences, together under 240 letters. [ours]
- Sentence case. Bold for one key word at most. No capitals for whole sentences, no words on top of a busy picture. [ours]

## Motion

- Move something only to show a change, a cause or an order. If nothing changes, keep it still. [strong]
- Stop after each idea and wait for the teacher. [strong]
- One thing moves at a time. Two may move together only if they belong together, such as cause and effect. [ours]
- Speed: 0.2 to 0.5 seconds for fades and small moves [common practice], 0.5 to 2 seconds for a motion the class must follow [ours]. Start and end softly. No bounces in the lesson itself.
- Anything that moves by itself for more than 5 seconds needs a way to stop it. In Animiva this is the Freeze button. [standard]
- Nothing flashes more than 3 times in a second. [standard]
- Respect the device setting for reduced motion. [standard]

## Characters and fun

- A friendly character helps school children learn a little and motivates them. [strong] A joke that has nothing to do with the lesson costs a little learning. [strong] So let the character react to the idea of the step.
- One character is usually enough. It speaks at two or three steps, stands beside the picture (`beside`), and is quieter in color than the lesson. [ours]
- Never let a joke leave a wrong fact behind.

## By age

| | Grades 1–2 | Grades 3–5 | Older students and adults |
| --- | --- | --- | --- |
| Steps | 3–5 | 4–7 | 4–12 |
| Words per step | up to 15 | up to 30 | up to 45 |
| Things on screen | 3–5 | up to 7 | as many as the idea needs, shown in steps |
| Characters | welcome | welcome | only if the teacher asks |

These numbers are ours. Adapt them to the class.

## Last check

- Look at each step for 3 seconds. Is it clear where to look? If not, make the rest quieter before you make the main thing louder.
- Look at it in gray. Is the main thing still clear?
- Look at it at one third of its size, as from the back row. Can you still read every word?
- Cover the character. Does the lesson still work?

## Where this comes from

- Emotional design (pleasant colors, faces): positive effect on retention, d = 0.39, and comprehension, d = 0.32, in 33 samples. The pleasant colors studied were mostly warm, bright and saturated, so this does not prove that soft is better. [Brom et al. 2018](https://doi.org/10.1016/j.edurev.2018.09.004). A larger update found similar effects. [Wong and Adesope 2021](https://ifp.nyu.edu/?p=1490708)
- Color contrast between important and decorative parts improved learning in two samples (128 and 140 students). Color alone improved mood and motivation, not learning. [Frontiers in Psychology 2024](https://doi.org/10.3389/fpsyg.2024.1393113)
- Children aged 4–7 were more attracted to toys as colors became lighter and less saturated, until they became too pale. Only 18 children, and toys, not lessons. [Study on color gradients](https://pmc.ncbi.nlm.nih.gov/articles/PMC10771309/)
- A strongly colored table disturbed structured play. Only 15 children aged 3–4. [Stern-Ellran et al. 2016](https://doi.org/10.3389/fpsyg.2016.01661)
- Leaving out extras, highlighting, labels close to the picture, words and motion together, stops between parts: median effects of 0.86, 0.70, 0.82, 1.31 and 0.67, mostly from short laboratory studies. [Mayer's principles](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf). A separate review of highlighting found a smaller effect, d = 0.38. [Alpizar et al. 2020](https://doi.org/10.1007/s11423-020-09748-7)
- Interesting but irrelevant extras: small negative effect, g = -0.16, in 50 studies. [Meta-analysis 2026](https://www.eurekalert.org/news-releases/1127304)
- Characters: g = 0.42 for learning and 0.48 for motivation in K–12. [Review of pedagogical agents](https://par.nsf.gov/servlets/purl/10591742). Another review found a smaller overall effect, g = 0.20, and flat characters did better than 3D ones. [Castro-Alonso et al. 2021](https://research.birmingham.ac.uk/en/publications/effectiveness-of-multimedia-pedagogical-agents-predicted-by-diver/)
- Animation against still pictures: d = 0.37. [Höffler and Leutner 2007](https://wikicap.ulb.be/images/e/ef/Hoffler_Leutner_2007.pdf)
- Stops: [Rey et al. 2019](https://doi.org/10.1007/s10648-018-9456-4)
- Type size and line length in grades 2 and 5: [PLoS ONE 2013](https://doaj.org/article/4b393b5e9f87496da73aa680a5986392). Fonts for children: [Education Sciences 2024](https://mdpi.com/2227-7102/14/8/854/htm)
- Speed of web animation: [web.dev](https://web.dev/articles/choosing-the-right-easing?hl=en)
- Accessibility: [contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [shapes](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html), [moving content](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide), [flashes](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes.html)

Last updated: 29 December 2026.
