# What is it?

The **Batch Mode** is a tool that enables users to evaluate multiple Scratch projects at once. It is designed especially for educators and researchers who need to analyze many student projects efficiently. Instead of analyzing projects one by one, Batch Mode processes a whole set of projects and returns detailed evaluation results via downloadable CSV files.

---

# Goals

- Save time by evaluating multiple projects simultaneously.
- Generate detailed reports with scores and detected bad coding habits.
- Allow offline or large-scale analysis using `.txt` or `.zip` uploads.
- Enable integration with **Personal Mode rubrics** for custom assessment.

---

# How it works

## Project Upload

You can upload your Scratch projects in two ways:

- **TXT File with URLs**: A `.txt` file containing one Scratch project URL per line.
- **ZIP File with `.sb3` Projects**: A `.zip` archive containing multiple `.sb3` files.

Additionally, you must provide a valid **email address** where the analysis results will be sent.

## Output

Once the analysis is completed, you will receive an **email** with:

- A summary of average scores and bad habits.
- A download link to a ZIP file containing several CSV files:
  - `main.csv`: Overall scores per project.
  - `deadCode.csv`, `duplicateScript.csv`, `spriteNaming.csv`, `backdropNaming.csv`: Breakdown of bad smells.
- If the analysis used a **Personal Mode rubric**, the scores will reflect the custom criteria.

---

# Usage Example

1. Go to the [Dr. Scratch Homepage](https://drscratch.org).
2. Search the **Batch Mode** section.
3. Upload either:
   - A `.txt` file with one Scratch URL per line, or
   - A `.zip` file with `.sb3` projects.
4. Enter your email address.
5. Click the **Analyze** button.
6. Wait for the results via email.

🖼️ Example screenshots:
### Screenshot of the Access from Main Page
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Batch-main.access.png?raw=true" width="500"/>

### Screenshot of the Message when using the Batch Mode
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/ETA.png?raw=true" width="500"/>

### Screenshot of the Email with the results of the Analysis
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/mail.png?raw=true" width="500"/>

### Screenshot of the CSV format
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/csv_exa.png?raw=true" width="500"/>

---

# Tips & Notes

- Each `.sb3` file or URL is analyzed independently as if submitted manually.
- The batch results are ideal for spreadsheet post-processing and large classroom evaluation.
- You can combine Batch Mode with **Personal Mode** to apply custom rubrics to each project.

---

# Related Resources

- 📘 [User Guide – Batch Mode (PDF)](https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/documents/User_Guide_Batch_Mode.pdf?raw=true)
- 🎞️ [Screencast – How to use Batch Mode (YouTube)](https://www.youtube.com/watch?v=O4jfIN8pF6Q&t=1s)
