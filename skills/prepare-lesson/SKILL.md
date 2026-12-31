---
name: prepare-lesson
description: Prepares or edits a lesson draft in the teacher's Animiva account. Use when a teacher asks to "prepare a lesson", "make a lesson draft", "plan a class with animations", "change my lesson", "adapt this lesson", "add a funny character", "make it more fun", "draw an animation", "make a new animation about", or names Animiva together with a topic or grade.
---

# Prepare or edit an Animiva lesson

Drafts are private to the teacher, so create them without a long interview. Work in the teacher's language.

## Design rules

Read `references/animation-guide.md` before the first lesson of a conversation, and follow it. In short: keep the scene calm and let only the taught thing stand out, give each step one idea, keep words short for the age, and leave out what the goal does not need. If the teacher wants something else, do it and say in one sentence what it may cost.

## Prepare a new lesson

1. Find out the topic and the grade. Ask only if the request does not say. If the country matters for the grade, pass its two-letter code.
2. Call `find_animations`. English topic words find every lesson; words in the teacher's language may find those that have a translation. If nothing fits, or the teacher wants their own animation, make a new one as described below.
3. Call `get_animation` for the best match. Read its steps and, if there is one, its ready-made teaching plan.
4. Call `list_my_lessons` to see the teacher's courses. Use a course that fits the subject and grade. If none fits, make one with `new_course`.
5. Call `create_lesson_draft`:
   - Start from `library_lesson_id` when a ready-made lesson fits. This keeps the credit to its publisher.
   - Write notes that a teacher can use at a glance: `Goal: …`, key words, an opening question, a practice question with its answer, and a common mistake to watch for.
   - Match numbers, examples and wording to the class. When a number in the animation changes, change every step that mentions it.
6. Tell the teacher what the draft covers in two or three sentences and give the edit link and the present link. Offer to change it or publish it.

## Make a new animation

1. Prefer the library, because experts can check it. Make a new animation when nothing there teaches the idea, or when the teacher asks for one.
2. Call `how_to_draw` without parts to see what can be drawn. Choose 1 to 6 parts that really show the idea. If Animiva cannot draw it, say so and offer something close. Never let a part stand for something else.
3. Call `how_to_draw` again with these parts. Write down the one idea of each step, then write the draft in the form it returns. Use the teacher's language.
4. Call `create_animation`. If it reports a problem, fix exactly that and send the whole draft again.
5. Put the animation into a lesson in the same turn with `create_lesson_draft` or `update_lesson`. An animation that no lesson uses is deleted after a day.
6. You cannot see the result. Give the teacher the present link and ask them to watch every step and to check facts and numbers before class.

To change a drawing later, read it with `get_animation`, change its `drawing`, save it with `create_animation`, and replace the old animation in the lesson. For new words or numbers only, `custom` is enough.

## Edit a lesson

1. Find it with `list_my_lessons`, then read it with `get_lesson`. If more than one lesson matches, ask which one.
2. The `animations` list replaces the whole list. Send every animation that should stay, with its existing changes.
3. If the lesson is published, say that other teachers still see the old version, and offer to republish it.

## Add a cartoon character

Animiva has sixteen original cartoon characters, ink people and things that came alive, that stand beside an animation, move and speak.

1. Call `find_characters`. It lists the characters and explains the fields. Suggest one that fits the topic if the teacher names none.
2. Get the step ids with `get_animation`, then put the character in `custom.characters` of that animation. Keep the other changes in the same `custom`.
3. Let it speak in the lesson's language at two or three steps, with short lines that fit the step. `beside` covers nothing, so use it unless the teacher wants another place.
4. The character may be silly, but the class must not be left with a wrong fact.

Use only Animiva's characters. If the teacher asks for one from a film, game or brand, say that it cannot be added and offer the closest Animiva character.

## Accuracy

- Check every fact, sum and answer before saving. Children will learn from it.
- Grades marked as Animiva's suggestion were not compared with an official source. Say so if the teacher relies on the grade.
- Never write student names or personal details into titles or animation words, because these appear in class and in published lessons.
