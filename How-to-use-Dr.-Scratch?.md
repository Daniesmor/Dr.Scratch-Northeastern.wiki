# Default Mode

## What is it?

The **Default Mode** is the standard evaluation tool of Dr. Scratch. It assesses Scratch projects across several computational thinking dimensions and identifies common bad coding practices (bad smells). It is aimed at educators, students, and anyone interested in improving code quality and understanding key programming concepts through Scratch.

This mode includes two sub-modes:
- **Vanilla Mode** (7 dimensions, scores from 0 to 3)
- **Extended Mode** (9 dimensions, scores from 0 to 4)

---

## Goals

- Provide a **detailed project evaluation** using computational thinking dimensions.
- Identify and report **bad habits** in Scratch projects.
- Allow **progress tracking** across multiple project iterations.
- Offer **flexibility** by supporting both basic and extended evaluation criteria.

---

## How it works

### Project Upload

There are two ways to submit a Scratch project:

- **By URL**: Paste the link to the public Scratch project.
- **By file**: Upload the `.sb3` file of your project.

> Make sure your Scratch project is shared publicly if using a URL.

### Result Visualization

Once the project is uploaded, the analysis is shown in a dashboard with:

- **Scores per Dimension**  
  - *Vanilla Mode*: Abstraction, Parallelism, Logic, Synchronization, Flow Control, User Interactivity, Data Representation.  
  - *Extended Mode*: All of the above + Math Operators and Motion Operators.

- **Bad Smells Detection**  
  - Duplicated Scripts  
  - Dead Code  
  - Sprites with default names  
  - Backdrops with default names  

- **Project Certificate**  
  - A downloadable summary of the project’s evaluation results.

- **Quick Access Links**  
  - Access to Comparison Mode or Recommender Assistant directly from the dashboard.

---

## Usage Example

1. Go to the [Dr. Scratch Homepage](https://drscratch.org).
2. Upload the project via URL or an `.sb3` file.
3. Click on:
   - `Analyze by URL` if you have pasted a Scratch project link.
   - `Analyze my project` if you have uploaded an `.sb3` file.
4. Review the evaluation scores from both modes (**Vanilla** or **Extended**) and feedback on bad habits.

🖼️ Example screenshots:
### Screenshot of the Access from Main Page
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Default-Main-Access.png?raw=true" width="500"/>  

### Screenshot of the Vanilla Mode Dashboard   
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Vanilla_Mode.png?raw=true" width="500"/>

### Screenshot of the Extended Mode Dashboard  
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Extended_Mode.png?raw=true" width="500"/>


---

## Tips & Notes

- You can switch between **Vanilla** and **Extended** mode directly from the dashboard tab.
- Use the **certificate** as a summary of progress for classroom or portfolio purposes.
- If you'd like to compare two projects, click on **Upload another project** to use Comparison Mode.
- If you want personalized feedback in chat format, access the **Recommender Assistant** from the animal icon on the dashboard.

---

## Related Resources

- [📘 User Guide – Default Mode (PDF)](../blob/main/documents/User_Guide_Default_Mode.pdf?raw=true)
- [🌐 Dr. Scratch Wiki - Default Mode](https://www.drscratch.org/learn/Modes/DefaultMode/)

---

# Batch Mode

## What is it?

The **Batch Mode** is a tool that enables users to evaluate multiple Scratch projects at once. It is designed especially for educators and researchers who need to analyze many student projects efficiently. Instead of analyzing projects one by one, Batch Mode processes a whole set of projects and returns detailed evaluation results via downloadable CSV files.

---

## Goals

- Save time by evaluating multiple projects simultaneously.
- Generate detailed reports with scores and detected bad coding habits.
- Allow offline or large-scale analysis using `.txt` or `.zip` uploads.
- Enable integration with **Personal Mode rubrics** for custom assessment.

---

## How it works

### Project Upload

You can upload your Scratch projects in two ways:

- **TXT File with URLs**: A `.txt` file containing one Scratch project URL per line.
- **ZIP File with `.sb3` Projects**: A `.zip` archive containing multiple `.sb3` files.

Additionally, you must provide a valid **email address** where the analysis results will be sent.

### Output

Once the analysis is completed, you will receive an **email** with:

- A summary of average scores and bad habits.
- A download link to a ZIP file containing several CSV files:
  - `main.csv`: Overall scores per project.
  - `deadCode.csv`, `duplicateScript.csv`, `spriteNaming.csv`, `backdropNaming.csv`: Breakdown of bad smells.
- If the analysis used a **Personal Mode rubric**, the scores will reflect the custom criteria.

---

## Usage Example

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

## Tips & Notes

- Each `.sb3` file or URL is analyzed independently as if submitted manually.
- The batch results are ideal for spreadsheet post-processing and large classroom evaluation.
- You can combine Batch Mode with **Personal Mode** to apply custom rubrics to each project.

---

## Related Resources

- [📘 User Guide – Batch Mode (PDF)](https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/documents/User_Guide_Batch_Mode.pdf?raw=true)
- [🌐 Dr. Scratch Wiki - Batch Mode](https://www.drscratch.org/learn/Modes/BatchMode/)
- [🎞️ Video Tutorial – How to use Batch Mode (YouTube)](https://www.youtube.com/watch?v=O4jfIN8pF6Q&t=1s)

---

# Personalized Mode

## What is it?

The **Personalized Mode** allows teachers and students to create custom evaluation rubrics tailored to their learning goals. This mode enables more flexible and meaningful assessments of Scratch projects, beyond the default scoring system. It is ideal for educators who want to emphasize certain skills or dimensions, and for students who want to engage in self-assessment.

---

## Goals

- Enable **customized evaluation** criteria for different educational contexts.
- Support **rubric-based assessments** that reflect specific learning goals.
- Empower **students to self-evaluate** and reflect on their work.
- Provide an **intuitive interface** to create and share rubrics.

---

## How it works

### Rubric Creation

1. Go to the Personalized Mode section on the Dr. Scratch homepage.
2. Use the **Rubric Creator Interface** to:
   - Select evaluation dimensions.
   - Assign a **maximum score** for each (from *None* to *Advanced*).
   - Get assistance via tooltips to understand each level.

3. Click **Generate Rubric** to create a custom rubric link.

### Rubric Sharing

- Once the rubric is generated, a **unique URL** is created.
- This URL can be shared with students or collaborators.
- Anyone with the link can upload a Scratch project for evaluation with that rubric.

### Project Upload

- Users can upload a project using:
  - A **Scratch URL**
  - A local `.sb3` file
  - A `.txt` file with multiple URLs
  - A `.zip` file with multiple `.sb3` projects

The tool evaluates the project(s) using the rubric defined in the shared link.

---

## Usage Example

1. Go to the [Dr. Scratch Homepage](https://drscratch.org).
2. Search the **Personalized Mode** section.
3. Create a rubric by adjusting sliders for each dimension.
4. Click **Generate Rubric** to obtain your personal rubric link.
5. Share the link or use it yourself to upload a project.

🖼️ Example screenshots:

### Screenshot of the Access from Main Page
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Personal-Main-Access.png?raw=true" width="500"/>

### Screenshot of the Generation of the Rubric
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Personal-Rubric-Creator.png?raw=true" width="500"/>

### Screenshot of an example of a Rubric URL
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Personal-Rubric-Generated.png?raw=true" width="500"/>

### Screenshot of the Evaluated Project
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Personal-Project-Evaluated.png?raw=true" width="500"/>

---

## Tips & Notes

- You can use this mode **together with Batch Mode** to evaluate many projects with the same rubric.
- Use this to create **genre-specific rubrics**, such as for Games, Music, Animations, etc.
- The URL generated by the rubric is unique and can be reused as many times as needed.

---

## Related Resources

- [📘 User Guide – Personalized Mode (PDF)](https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/documents/User_Guide_Personal_Mode.pdf?raw=true)
- [🌐 Dr. Scratch Wiki - Personalized Mode](https://www.drscratch.org/learn/Modes/PersonalMode/)
- [🎞️ Video Tutorial – How to use Personalized Mode (YouTube)](https://www.youtube.com/watch?v=I2mqLhDJZnM)

---

# Comparison Mode

## What is it?

The **Comparison Mode** allows users to analyze and compare two Scratch projects side by side. It highlights similarities, differences, and changes in computational thinking dimensions, block usage, and bad coding practices. This mode is particularly useful for educators tracking student progress or developers evaluating the evolution of a project over time.

---

## Goals

- **Compare** two versions of a project to visualize improvement or regression.
- Detect and explain **differences in quality, structure, and complexity**.
- Identify which **bad smells** have been solved or newly introduced.
- Support **iterative evaluation** in classrooms or self-paced learning.

---

## How it works

### Project Upload

Users must upload two projects:

- **Original Project** and **New Project**

There are **three upload options**:
- Two Scratch **URLs**
- Two local `.sb3` files
- One URL and one `.sb3` file

Additionally, users must indicate whether the "New Project" is an updated version of the original.

### Result Visualization

After upload, a detailed comparison dashboard is shown, with two main sections:

#### Main Section
- Shows differences in:
  - Overall **Score**
  - **Sprites and block usage**
  - **Bad smells**  
- Uses color coding:
  - 🟩 Green: improvement (fewer bad smells, better score)
  - ⚫ Black: no change
  - 🟥 Red: regression (more bad smells, lower score)

#### More Information Section
- **Similarity percentage** between both projects
- **Block types distribution** (pie chart)
- **Dimension-by-dimension scores**
- Detailed list of bad smells per project

---

## Usage Example

1. Go to the [Dr. Scratch Homepage](https://drscratch.org).
2. Search the **Comparison Mode** section.
3. Upload the two projects (URL, `.sb3`, or combination).
4. Mark if the second project is a newer version.
5. Click **Compare Projects**.
6. Explore the dashboard with summary and detailed comparison.

🖼️ Example screenshots:

### Screenshot of the Access from Main Page
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Comparison-Main-Access.png?raw=true" width="500"/>

### Screenshot of the Project Uploader Page
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Comparison-Project-Uploader.png?raw=true" width="500"/>

### Screenshot of the Main Section
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Comparison-Main-Information.png?raw=true" width="500"/>

### Screenshot of the More Information Section
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Comparison-More-Information.png?raw=true" width="500"/>

---

## Tips & Notes

- This mode is ideal for checking student **project improvement over time**.
- Can be accessed directly from the **Default Mode dashboard**.
- Color-coded metrics help interpret the comparison at a glance.
- **Click "Show More"** in the dashboard to expand the detailed view.

---

## Related Resources

- [📘 Technical Report – Comparison Mode (PDF)](https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/documents/User_Guide_Comparison_Mode.pdf?raw=true)
- [🌐 Dr. Scratch Wiki - Comparison Mode](https://www.drscratch.org/learn/Modes/ComparisonMode/)
- [🎞️ Video Tutorial – How to use Comparison Mode (YouTube)](https://www.youtube.com/watch?v=oFf727vgL44)

---

# Recommender Assistant

## What is it?

The **Recommender Assistant** is an interactive chatbot-like tool that helps users identify and fix “bad smells” in their Scratch projects. It simulates a conversational experience where the system provides step-by-step suggestions on how to improve the project, using friendly dialogue and clear examples.

It is designed especially for young learners and the general public, providing an engaging and educational experience while promoting better coding habits.

---

## Goals

- Simulate a **chatbot-style** interaction for Scratch project improvement.
- Provide **personalized feedback** on detected bad coding practices.
- Educate users on **why** certain issues are important and how to fix them.
- Encourage **incremental improvements** through friendly conversation.

---

## How it works

### Accessing the Assistant

You can access the Recommender Assistant in two ways:

1. From the **Dr. Scratch Homepage** → click the “Recommender Assistant” section.
2. From the **Default/Personal Mode dashboards** → click the animal icon (e.g., Monkey, Cat, or Ferret).

> Only works with **public Scratch URLs** (no local `.sb3` files).

### Interaction Flow

1. **Detection**  
   The system analyzes the project and identifies one bad smell at a time (in priority order):
   - Duplicate scripts
   - Dead code
   - Sprites with default names
   - Backdrops with default names

2. **Feedback Dialog**  
   The assistant gives feedback with a friendly structure:
   - Small joke to start
   - Identification of the bad smell
   - Explanation of what it is and why it matters
   - Visual aid (when applicable)
   - Suggested fix
   - Farewell

3. **Fix & Verify**  
   After fixing the project in Scratch, the user clicks **“Fixed it!”**  
   Dr. Scratch re-analyzes the project and:
   - Congratulates the user if fixed
   - Encourages retry if not

4. The cycle repeats until all bad smells are resolved.

---

## Usage Example

1. Go to the [Dr. Scratch Homepage](https://drscratch.org).
2. Search the **Recommender Assistant** section.
3. Paste the URL of a public Scratch project.
4. Follow the chat-like feedback to fix issues step-by-step.
5. After making changes, return and click **Fixed it!** to verify progress.

🖼️ Example screenshots:

### Screenshot of the Access from Main Page
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Recommender-Main-Section.png?raw=true" width="500"/>

### Screenshot of Feedback in Backdrop Naming
<img src="https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/static/app/images/Recommender-Feedback.png?raw=true" width="500"/>

---

## Tips & Notes

- Only **one bad smell is shown at a time**, to avoid overwhelming users.
- Duplicate code feedback includes **two tabs**: one for detection, one for suggested refactor.
- Encouraging messages help keep the user motivated.
- Ideal for younger students or first-time coders.

---

## Related Resources

- [📘 Technical Report – Recommender Assistant (PDF)](https://github.com/Daniesmor/Dr.Scratch-Northeastern/blob/main/documents/User_Guide_Recommender_Assistant.pdf?raw=true)
- [🌐 Dr. Scratch Wiki - Recommender Assistant](https://www.drscratch.org/learn/Modes/RecommenderAssistant/)
- [🎞️ Video Tutorial – How to use Recommender Assistant (YouTube)](https://www.youtube.com/watch?v=pTjitRVsM-s)
