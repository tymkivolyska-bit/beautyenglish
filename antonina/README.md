# Antonina's Beauty English (A2)

Antonina's page (owner of OKO lash & brow studio), published with GitHub Pages:
https://tymkivolyska-bit.github.io/beautyenglish/antonina/

Tabs: About & homework, This autumn (from the Miro board), Flashcards (British voice), Test, Progress.

- `index.html`: the page. Homework tasks and the autumn lessons are written in it.
- `lessons.js`: the Lessons tab. One block per lesson (aim, words, speech, listening quiz, grammar practice, voice toolkit, pitch planner, homework). To add a lesson, copy the Lesson 1 block, give it a new `id` (`l2`...) and `n`, and fill it in; leave out any part a lesson doesn't have. The newest lesson shows open at the top. Put the lesson's homework in the Homework card in `index.html` too.
- `cards.js`: all flashcards, as `window.LESSONS` (topic → groups → `[English, Ukrainian, note]`). Add new words at the end of a group. Don't rename existing words, topic ids or group names: her saved progress is keyed on them.
- `img/`: the make-up photo and the wavy pink frame.

## Saving her answers
- Every answer, card rating, test and homework tick is saved in the browser Antonina uses.
- Lesson exercises (grammar answers, quiz picks, pitch notes, self-ratings) are saved on her device too.
- With her personal link, each finished test, each grammar check in a lesson, each homework tick and the "Send my progress to my teacher" button send a Telegram message to the teacher (same setup as Alyona's page).
- Make the link at `antonina/#teacher` (link at the bottom of the page): paste the bot token, find the chat, send a test message, copy the link and send it to Antonina. If Telegram is offline, messages wait on her device and are sent next time.
