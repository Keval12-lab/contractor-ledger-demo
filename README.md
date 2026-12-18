# Contractor ledger · Attendance and advances

What is still owed to a worker after a partial day and an advance? This offline example isolates one calculation from my contractor management project.

![Illustrated calculation showing due, settled and credit states](preview.gif)

**[Download the demo](index.html)** using GitHub’s Download raw file button and open it in a browser. No installation, login or network access is required.

| Try this | Expected result |
| --- | --- |
| ₹1,000 daily rate, 1.5 days, ₹400 advance | ₹1,100 due |
| Change the advance to ₹1,500 | Settled |
| Change the advance to ₹1,600 | ₹100 credit |
| Clear a field | Validation message |

[View mobile screenshot](mobile.png) · Checked in Chromium at 360 px and 1100 px for balance, credit, settlement, invalid input and reset. No external requests were observed.

## Implementation

The demo uses plain HTML, CSS and JavaScript. Native numeric inputs constrain the values. Each change recalculates the result and announces it through a live output. Reset restores the example.

The private application uses React, TypeScript and Supabase for projects, workers, attendance and transaction records. This sample uses fictional figures and contains no backend, authentication or persistent storage.

Built by [Keval Rathod](https://github.com/Keval12-lab).
