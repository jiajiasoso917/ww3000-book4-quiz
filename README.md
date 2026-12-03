# WW3000 Book 4 Quiz

Book 4, Lesson 1 first (35 questions, from Test Booklet 4, Lesson 1 Test, pp. 1-4).
Answers are from the word meanings in the test itself; the answer key is at the back of the workbook, not beside the questions.

## How it works
- One lesson at a time, one link per lesson (`?lesson=1` — only L1 is built so far).
- Questions and options are reshuffled with Fisher-Yates on every open and every retry.
- After submitting: score + full answer review (student answer vs correct answer, right/wrong).
- Exactly one retry. After the second attempt the retry button disappears.
- Students open the link without logging in; they fill in name and class.

## Scores
- Supabase is not configured yet: `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `index.html` are blank.
  In that mode scores are not saved; students use "Copy score" to send the score to the teacher.
- To save scores, create a free Supabase project with a `results` table
  (name, class, lesson, score, correct_count, submitted_at) and an `assignments`
  table (class, lesson), then fill in the two constants in `index.html`.

## Publish
GitHub Pages: Settings > Pages > Deploy from a branch > main. Site: https://jiajiasoso917.github.io/ww3000-book4-quiz/
