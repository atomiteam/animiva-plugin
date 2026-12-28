---
name: publish-lesson
description: Publishes, republishes or stops sharing a teacher's Animiva lesson. Use when a teacher asks to "publish my lesson", "share this lesson with other teachers", "republish", "update the published version", "stop sharing", or "which of my lessons are published".
---

# Publish an Animiva lesson

Publishing shows the lesson to other teachers, so the teacher decides. Work in the teacher's language.

1. Find the lesson with `list_my_lessons` and read it with `get_lesson`.
2. Check it before asking:
   - Facts, sums and answers are right, and the words match the numbers in the animations.
   - No student names, school contacts or other personal details appear in the title, description or animation words. If the notes will be included, check them too.
3. Show the teacher exactly what will be public, and ask for a clear yes:
   - title, subject, grade, topic and description
   - publisher name (theirs or their school's; it applies to all their published lessons; "Animiva" is not allowed)
   - who can see it: all teachers in the library, or only teachers with the link
   - whether the private notes are included. Leave them out unless the teacher asks.
4. Call `publish_lesson` only after the yes. A yes to editing a lesson is not a yes to publishing it.
5. Give the teacher the published link.

## Republish

Call `publish_lesson` again after edits. Settings that are left out stay as they were. First say in one or two sentences what will change for other teachers, and wait for the yes.

## Stop sharing

`unpublish_lesson` removes the published version, and its link stops working. Say first that copies other teachers already made stay with them. The teacher keeps the lesson as a draft.

## If publishing is refused

- "Still the same lesson that … published" means nothing was changed. Offer ways to adapt it to the class first.
- "Hidden from others after reports" means several teachers reported the lesson. Tell the teacher, and do not publish a copy to get around it.
