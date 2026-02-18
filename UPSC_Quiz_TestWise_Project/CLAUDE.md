# UPSC Quiz TestWise Project

## Project Overview
A single-page web application for UPSC (Union Public Service Commission) exam preparation featuring an interactive MCQ quiz with advanced TestWise analysis capabilities.

## Architecture
- **Type**: Single-file HTML application
- **Structure**: Monolithic HTML file with embedded CSS and JavaScript
- **Dependencies**:
  - jsPDF 2.5.1 (PDF generation)
  - jsPDF-AutoTable 3.8.2 (table formatting in PDFs)

## Key Features
1. **Quiz System**
   - Multiple choice questions with single correct answers
   - Question difficulty levels: Easy, Moderate, Difficult
   - Chapter/topic tagging for questions
   - Progress tracking with visual progress bar

2. **TestWise Analysis**
   - Surety levels: Absolutely Sure, Maybe, Just Guessing, Left Blank
   - Custom remarks/notes for each question
   - Quick remark chips: "Confused between options", "Need revision", "Silly mistake", "Time pressure"
   - Detailed performance analytics

3. **Results & Analytics**
   - Score calculation and percentage display
   - Breakdown by difficulty level
   - Surety-wise analysis
   - Chapter-wise performance tracking
   - Downloadable PDF report with comprehensive analysis

4. **User Experience**
   - Gradient background design (purple theme)
   - Smooth animations and transitions
   - Responsive layout
   - Real-time feedback on answer selection
   - Review functionality for all questions

## File Structure
```
UPSC_Quiz_TestWise_Project/
├── UPSC_Quiz_TestWise.html    # Main application file
└── CLAUDE.md                   # This file
```

## Code Organization
The HTML file contains three main sections:
1. **Styles (CSS)**: Lines ~10-600
   - Responsive design patterns
   - Color scheme: Blues (#1a5490), greens (#4caf50), oranges (#ff9800)
   - Animation keyframes for smooth transitions

2. **Markup (HTML)**: Lines ~600-678
   - Container structure
   - Start screen with user name input
   - Question display templates
   - Results dashboard

3. **Logic (JavaScript)**: Lines ~678+
   - Quiz state management
   - Question navigation
   - Answer validation
   - Analytics calculation
   - PDF report generation

## Data Structure
Questions array contains objects with:
```javascript
{
  question: "Question text",
  options: ["A", "B", "C", "D"],
  correct: index, // 0-3
  difficulty: "Easy|Moderate|Difficult",
  chapter: "Chapter name",
  explanation: "Detailed explanation"
}
```

## Design Patterns
- **State Management**: Global variables track quiz progress, user answers, surety levels, and remarks
- **Event-Driven**: Click handlers for navigation, answer selection, and UI interactions
- **Progressive Disclosure**: Start screen → Quiz → Results flow
- **Immediate Feedback**: Visual indicators for correct/incorrect answers

## Styling Conventions
- Color palette:
  - Primary: #1a5490 (blue)
  - Success: #4caf50 (green)
  - Warning: #ff9800 (orange)
  - Error: #f44336 (red)
  - Surety: #6a1b9a (purple)
- Border radius: 8-20px for rounded corners
- Box shadows for depth
- Gradient backgrounds for visual appeal

## Future Enhancement Areas
- Question bank management (add/edit/delete questions)
- Data persistence (localStorage or backend integration)
- Multiple quiz modes (timed, practice, mock test)
- User authentication and progress tracking across sessions
- Export/import question sets
- Mobile app version

## Development Notes
- All code is contained in a single HTML file for easy deployment
- No build process required - runs directly in browser
- External dependencies loaded via CDN
- Compatible with modern browsers (Chrome, Firefox, Safari, Edge)
