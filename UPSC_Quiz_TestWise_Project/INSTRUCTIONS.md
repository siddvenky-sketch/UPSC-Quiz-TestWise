# 📘 Complete Guide: Shareable Quiz with Auto-Recording Results

> **Author**: Created for Siddharth (sidd.venky@gmail.com)
> **Last Updated**: 13 February 2026
> **Status**: ✅ Working & Tested

---

## 🏗️ Architecture Overview

This system has **3 components** that work together:

```
┌─────────────────┐       ┌──────────────────────┐       ┌──────────────────┐
│   STUDENT        │       │     NETLIFY            │       │  GOOGLE SHEETS     │
│   (Browser)      │──────▶│  (Free Static Host)    │       │  (Data Storage)    │
│                  │       │  Serves the HTML quiz  │       │                    │
│  Opens link      │       └──────────────────────┘       │  Timestamp         │
│  Takes quiz      │                                        │  Name              │
│  Submits score   │───────────────────────────────────────▶│  Score             │
│                  │    (Direct POST to Google Apps Script)  │  Total             │
└─────────────────┘                                        │  Percentage        │
                                                            └──────────────────┘
```

### How It Works (In Plain English)
1. You share a **Netlify link** with students (e.g., `https://your-quiz.netlify.app`).
2. The student opens the link, enters their **name**, and takes the quiz.
3. When the quiz ends, the browser sends their **name + score** directly to a Google Apps Script URL.
4. The Google Apps Script receives that data and **writes a new row** in your Google Sheet.
5. You open the Google Sheet anytime to see all student results.

---

## 📂 File Structure

```
Downloads/
├── UPSC_Interactive_Quiz.html    ← The master quiz file (edit this)
├── UPSC_Quiz_Deploy/
│   └── index.html                ← Copy of the quiz (drag this folder to Netlify)
└── INSTRUCTIONS.md               ← This document
```

---

## 🔧 PHASE 1: Create the Quiz HTML File

### 1.1 Quiz Structure

The HTML file is a single, self-contained file with everything inside it:
- **CSS styles** (in the `<style>` tag)
- **HTML structure** (the quiz UI)
- **JavaScript logic** (in the `<script>` tag)
- **Question data** (a JSON array called `questionsData`)

### 1.2 Key Components in the HTML

| Component | Purpose |
|---|---|
| `startScreen` div | Captures the student's name before the quiz begins |
| `quizApp` div | Contains the progress bar, questions, options, and feedback |
| `results` div | Shows the final score after all questions are answered |
| `SUBMISSION_URL` variable | The Google Apps Script URL where data is sent |
| `questionsData` array | All 20 MCQ questions with options, answers, and explanations |

### 1.3 Question Data Format

Each question in the `questionsData` array follows this structure:

```javascript
{
    "id": 1,
    "difficulty": "Easy",          // "Easy", "Moderate", or "Difficult"
    "chapter": "Chapter Name",
    "question": "Question text...",
    "options": [
        "(a) Option A",
        "(b) Option B",
        "(c) Option C",
        "(d) Option D"
    ],
    "answer": "c",                  // lowercase letter: a, b, c, or d
    "explanation": "Detailed explanation..."
}
```

### 1.4 Data Submission Code (Inside showResults function)

When the quiz finishes, this code runs:

```javascript
const data = {
    name: studentName,               // From the start screen input
    score: score,                     // Number of correct answers
    total: questionsData.length,      // Total questions (20)
    percentage: percentage + "%"      // e.g., "75.0%"
};

fetch(SUBMISSION_URL, {
    method: 'POST',
    mode: 'no-cors',                  // Required for Google Apps Script
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
});
```

> **Why `mode: 'no-cors'`?**: Google Apps Script does not support standard CORS headers.
> Using `no-cors` allows the browser to send the data without being blocked.
> The trade-off is that we cannot read the response, but the data still reaches the server.

---

## 🔧 PHASE 2: Set Up Google Sheets Backend

### 2.1 Create the Google Sheet

1. Go to [Google Sheets](https://sheets.google.com).
2. Create a **New** blank spreadsheet.
3. Name it (e.g., "UPSC Quiz Results").
4. In **Row 1**, type these headers:

| A | B | C | D | E |
|---|---|---|---|---|
| Timestamp | Name | Score | Total | Percentage |

### 2.2 Create the Google Apps Script

1. In your Google Sheet, click **Extensions** > **Apps Script**.
2. Delete ALL existing code in `Code.gs`.
3. Paste this code **exactly** (no extra characters before or after):

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);

  sheet.appendRow([
    new Date(),
    data.name,
    data.score,
    data.total,
    data.percentage
  ]);

  return ContentService.createTextOutput(JSON.stringify({"result":"success"}))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Click **Save** (Ctrl+S or the disk icon).

### 2.3 Deploy as Web App

1. Click the blue **Deploy** button (top right).
2. Select **New deployment**.
3. Click the gear icon next to "Select type" and choose **Web app**.
4. Set the following:
   - **Description**: `Quiz Backend` (or anything)
   - **Execute as**: `Me (your-email@gmail.com)`
   - **Who has access**: ⚠️ **Anyone** ⚠️ (This is critical!)
5. Click **Deploy**.
6. If you see "Google hasn't verified this app":
   - Click **Advanced** (bottom left).
   - Click **Go to [Project Name] (unsafe)**.
   - Click **Allow**.
7. **Copy the Web App URL** (it looks like `https://script.google.com/macros/s/.../exec`).

### 2.4 Common Pitfalls

| Problem | Cause | Solution |
|---|---|---|
| Data not appearing in sheet | "Who has access" is not set to "Anyone" | Change it to "Anyone" and create a **new** deployment |
| Script error / blank response | Markdown backticks (```) pasted into the code editor | Delete any ``` lines; code must start with `function` |
| Old code running after edits | Google caches old deployments | Always create a **New deployment** after editing code |
| Authorization popup | First-time deployment requires permission | Click Advanced > Go to Project > Allow |

---

## 🔧 PHASE 3: Connect Quiz to Backend

### 3.1 Add the URL to the Quiz

1. Open `UPSC_Interactive_Quiz.html` in a text editor.
2. Find this line (around line 453):

```javascript
const SUBMISSION_URL = "";
```

3. Paste your Web App URL inside the quotes:

```javascript
const SUBMISSION_URL = "https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec";
```

4. Save the file.

### 3.2 Current Working URL

The currently configured URL in your quiz file is:
```
https://script.google.com/macros/s/AKfycbxNI3-WbajtJzknIsMcCRr8PY7E6Im-IeVSok4NIHGvJniJ_d4bio5iaa9mSvploGHpfg/exec
```

> ⚠️ **If you ever re-deploy** the Apps Script, you will get a NEW URL.
> You must update this line in the HTML file AND re-upload to Netlify.

---

## 🔧 PHASE 4: Host on Netlify (Get a Shareable Link)

### 4.1 Prepare the Deployment Folder

The folder `UPSC_Quiz_Deploy/` must contain a file named `index.html`.
This is a copy of your quiz file renamed to `index.html`.

To update it (if you made changes to the quiz):
```bash
cp UPSC_Interactive_Quiz.html UPSC_Quiz_Deploy/index.html
```

### 4.2 Deploy to Netlify

1. Go to [Netlify Drop](https://app.netlify.com/drop).
2. Drag and drop the `UPSC_Quiz_Deploy` **folder** onto the page.
3. Netlify will upload it and give you a link (e.g., `https://phenomenal-kulfi-cb04c6.netlify.app`).

### 4.3 Claim Your Site (Important!)

Without a Netlify account, the site **expires in 1 hour**.

1. Click **Sign up for free** on the Netlify page.
2. Create an account (you can use your Google account).
3. The site becomes **permanent** and you can rename the URL.

### 4.4 Update the Site (After Making Changes)

If you ever edit the quiz file:
1. Copy the updated file to the deploy folder:
   ```bash
   cp UPSC_Interactive_Quiz.html UPSC_Quiz_Deploy/index.html
   ```
2. Go to your Netlify dashboard > your site > **Deploys** tab.
3. Drag and drop the `UPSC_Quiz_Deploy` folder again.
4. The site updates instantly.

---

## 🔧 PHASE 5: Share with Students

### 5.1 The Link

Share this link with students via WhatsApp, email, or any messaging app:

```
https://phenomenal-kulfi-cb04c6.netlify.app
```

*(Replace with your actual Netlify URL after claiming)*

### 5.2 Student Experience

1. Student opens the link on any device (phone, tablet, laptop).
2. Sees a **Welcome screen** with a name input field.
3. Enters their name and clicks **Start Quiz**.
4. Answers 20 MCQ questions one by one.
5. Sees their **score, percentage, and grade** at the end.
6. Their data is **automatically recorded** in your Google Sheet.

### 5.3 Teacher Experience

1. Open [your Google Sheet](https://sheets.google.com).
2. See all student submissions with:
   - Timestamp (when they submitted)
   - Name (what they entered)
   - Score (correct answers)
   - Total (20)
   - Percentage

---

## 📋 Quick Reference: Making a New Quiz

To create a new quiz using this same system:

1. **Duplicate** `UPSC_Interactive_Quiz.html`.
2. **Replace** the `questionsData` array with new questions (same JSON format).
3. **Update** the title and header text.
4. Keep the same `SUBMISSION_URL` (data goes to the same sheet) OR create a new sheet + script for a separate record.
5. Copy to `UPSC_Quiz_Deploy/index.html` and re-upload to Netlify.

---

## 🛠️ Troubleshooting

| Issue | Solution |
|---|---|
| Quiz loads but data doesn't save | Check the `SUBMISSION_URL` is correct and the Apps Script is deployed with "Anyone" access |
| "Google hasn't verified this app" | Click Advanced > Go to Project (unsafe) > Allow |
| Site says "Page not found" | Make sure the file is named `index.html` inside the folder |
| Netlify site expired | Sign up for a free Netlify account and claim the site |
| Need to change questions | Edit the `questionsData` array in the HTML file, then re-deploy |
| Students see old version | Re-upload the folder to Netlify; clear browser cache |

---

## 🔮 Future Enhancements (Ideas)

- [ ] Add more fields (e.g., Class, Section, Roll Number)
- [ ] Add a timer for each question
- [ ] Record individual question responses (not just total score)
- [ ] Integrate with TestWise or other assessment platforms
- [ ] Add multiple quiz themes/subjects
- [ ] Email results to students automatically
