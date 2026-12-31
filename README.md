# Animiva for Claude

Animiva helps teachers present short, step-by-step animations in class. This plugin lets Claude work on the lessons in your own Animiva account.

## What it does

- **Prepare lesson drafts** from Animiva's animations and ready-made lessons
- **Make new animations** from Animiva's drawing parts when nothing in the library fits
- **Edit** the title, notes, words, numbers and steps of your lessons
- **Add funny cartoon characters** from [Animiva's own cast](https://animiva.org/characters.html) that react to the steps
- **Publish and republish** a lesson after you agree to what will be public
- **List your own lessons** and see which ones are published

Try: "Prepare a lesson on equal groups for my 2nd graders" or "Which of my lessons are published?"

## Set up

1. Sign in once at https://animiva.org with Google. Accounts are free.
2. Install the plugin:
   - **Claude Code:** run `/plugin marketplace add atomiteam/animiva-plugin`, then `/plugin install animiva@animiva`.
   - **Claude app:** add `https://animiva.org/mcp` as a custom connector.
3. Connect Animiva when Claude asks, check what Claude may do, and press Allow.

## What it connects to

The plugin contains two skills and one connection, to `https://animiva.org/mcp`. It runs no code on your computer and reads no files or stored keys. Claude sends Animiva only the lesson details that a request needs. Animiva returns only your own courses, lessons and animations, its public library, and the rules for making new animations.

Claude cannot delete your lessons or courses. To end access, open **Connected apps** on animiva.org.

## Help

- Setup and problems: https://animiva.org/claude.html
- Privacy: https://animiva.org/privacy.html
- Contact: https://animiva.org/support
