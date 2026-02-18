# 🧠 TestWise Integration Plan
## Merging the Mock Test Analysis Sheet into the Interactive Quiz

---

## 1. Current Understanding of the Analysis Sheet

### Sheet1 — Student Input (Per Question)
After attempting a test, the student fills in this data for each question:

| Column | Field | Input Type | Options |
|---|---|---|---|
| A | Q.No | Auto (1-100) | — |
| B | Attempt | Dropdown | Correct, Incorrect, Unanswered |
| C | Surety | Dropdown | 100%, 50%, 33%, Blind Guess |
| D | Source | Dropdown | Direct from Textbook/Notes, Indirect (Inferred), Unseen/Unstudied Material |
| E | Difficulty | Dropdown | Easy, Medium, Difficult |
| F | Nature of Qs | Dropdown | Factual, Conceptual, Concept Applied, Mixed |
| G | Remark | Free text | Reason for incorrect/unattempted answer |

### Summary Tab — Auto-Generated Dashboard
Cross-tabulates results across 3 dimensions:

**Rows (Categories):**
- **By Surety**: 100%, 50%, 33%, Blind Guess, Overall
- **By Source**: Direct, Indirect, Unseen, Overall
- **By Difficulty**: Easy, Medium, Difficult, Overall

**Columns (Outcomes):**
- Overall count
- Attempted & Correct
- Attempted & Incorrect
- Unattempted
- Blank (not filled)

**Example insight**: "Of the 8 questions where I was 100% sure, I got 6 correct and 2 incorrect → 75% accuracy when confident"

### Sheet4 — Prototype Data
- 23 sample questions with actual data filled in
- Uses UPSC marking: +2.00 (correct), -0.67 (incorrect), 0 (unattempted)
- Includes Correct Answer and Your Answer columns for verification

---

## 2. What We're Building (The Vision)

### Before (Current System)
```
Student takes quiz → Score sent to Google Sheet → Teacher sees name + score
```

### After (TestWise Integration)
```
Student takes quiz → Per-question analysis captured → 
  → Summary dashboard shown to student IN the quiz itself
  → Summary PDF auto-generated and downloadable
  → Detailed data sent to Google Sheet for teacher
```

### Key Changes

| Feature | Current Quiz | New TestWise Quiz |
|---|---|---|
| **Per-question data** | Only correct/incorrect | + Surety, Source, Difficulty, Nature |
| **Student sees** | Just final score + grade | Full diagnostic dashboard + PDF |
| **Teacher sees** | Name, Score, Total, % | All per-question details + analysis |
| **Surety input** | None | Student selects confidence BEFORE answering |
| **Source/Difficulty/Nature** | None | Pre-tagged in question data by teacher |
| **PDF report** | None | Auto-generated summary PDF at the end |

---

## 3. Implementation Phases

### Phase 1: Enrich Question Data (Teacher Side)
Add metadata to each question in `questionsData`:

```javascript
{
    "id": 1,
    "difficulty": "Easy",           // Already exists!
    "chapter": "Chapter Name",      // Already exists!
    "question": "...",
    "options": ["(a)...", "(b)...", "(c)...", "(d)..."],
    "answer": "c",
    // NEW FIELDS:
    "source": "Direct",             // Direct / Indirect / Unseen
    "nature": "Factual"             // Factual / Conceptual / Concept Applied / Mixed
}
```
> Note: `difficulty` already exists in the current quiz data!

### Phase 2: Add Surety Input (Student Side)
Before the student clicks an answer option, they must select their confidence level:

```
┌─────────────────────────────────────────────┐
│  Question 3 of 20                           │
│                                             │
│  How confident are you?                     │
│  [100%] [50%] [33%] [Blind Guess]           │
│                                             │
│  Consider the following statements...       │
│  (a) Option A                               │
│  (b) Option B                               │
│  (c) Option C                               │
│  (d) Option D                               │
└─────────────────────────────────────────────┘
```

### Phase 3: Capture Per-Question Data
For each question, store:

```javascript
userAnswers[i] = {
    questionId: 1,
    selectedOption: "c",
    correctOption: "b",
    isCorrect: false,
    surety: "100%",           // Student's input
    source: "Direct",         // From question metadata
    difficulty: "Easy",       // From question metadata
    nature: "Factual",        // From question metadata
    marks: -0.67              // Calculated: +2 / -0.67 / 0
};
```

### Phase 4: Build In-Quiz Summary Dashboard
After the quiz ends, show the TestWise analysis dashboard (replacing the simple score screen):

```
┌───────────────────────────────────────────────────────┐
│  📊 Your Performance Analysis                         │
│                                                       │
│  Score: 14/20 (70%)  |  Marks: 24.69/40               │
│                                                       │
│  ── By Confidence Level ──────────────────────────────│
│  Surety    | Total | ✅ Correct | ❌ Incorrect | ⬜ Skip │
│  100%      |   8   |     6      |      2       |   0    │
│  50%       |   5   |     3      |      2       |   0    │
│  33%       |   4   |     3      |      1       |   0    │
│  Blind     |   3   |     2      |      0       |   1    │
│                                                       │
│  ── By Source ────────────────────────────────────────│
│  Source    | Total | ✅ Correct | ❌ Incorrect | ⬜ Skip │
│  Direct   |  10   |     8      |      2       |   0    │
│  Indirect |   6   |     4      |      1       |   1    │
│  Unseen   |   4   |     2      |      2       |   0    │
│                                                       │
│  ── By Difficulty ───────────────────────────────────│
│  Level    | Total | ✅ Correct | ❌ Incorrect | ⬜ Skip │
│  Easy     |   7   |     6      |      1       |   0    │
│  Medium   |   8   |     5      |      2       |   1    │
│  Difficult|   5   |     3      |      2       |   0    │
│                                                       │
│  [📥 Download PDF Report]  [🔄 Restart Quiz]          │
└───────────────────────────────────────────────────────┘
```

### Phase 5: Generate PDF Report
Using JavaScript (jsPDF library), auto-generate a downloadable PDF containing:
1. Student name, date, quiz title
2. Score summary
3. The 3 analysis tables (Surety, Source, Difficulty)
4. Per-question breakdown (Question → Your Answer → Correct Answer → Marks)
5. Personalized recommendations based on weak areas

### Phase 6: Enhanced Google Sheet Submission
Send richer data to the teacher's Google Sheet:

**Sheet: Summary**
| Timestamp | Name | Score | Total | Percentage | Marks | Surety Accuracy | Weak Areas |

**Sheet: Details (Optional)**
| Timestamp | Name | Q.No | Attempt | Surety | Correct? | Marks |

---

## 4. Questions for You (Please Confirm)

Before I start building, I need your input on these:

1. **Surety input timing**: Should students pick confidence BEFORE seeing the options, or BEFORE submitting their answer? (I recommend: after seeing options but before clicking one)

2. **Source & Nature tagging**: These are teacher-defined per question (not student input), correct? The student only inputs Surety?

3. **Marking scheme**: Is it always +2.00 / -0.67 / 0? Or should this be configurable?

4. **Remark field**: Should students be able to type a remark for each question? (This adds friction — optional?)

5. **PDF**: Should the PDF also include the full question text + explanation for incorrect answers? (Could be long but very useful for revision)

6. **Google Sheet**: Do you still want data going to Google Sheets for the teacher, or is the PDF enough?

---

## 5. Tech Stack (No Changes Needed)

Everything stays as a single HTML file:
- **HTML/CSS/JS** — Same as current quiz
- **jsPDF** — Loaded via CDN for PDF generation (no install needed)
- **Google Apps Script** — Same backend for teacher data
- **Netlify** — Same hosting

No frameworks, no build tools, no complexity!
