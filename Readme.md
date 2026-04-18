# 🧠 Resume Screening & Candidate Ranking System

## 🎯 Objective

To build a machine learning–based system that automatically analyzes resumes, matches them with a job description, and ranks candidates based on their relevance to the role.

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* TF-IDF Vectorization
* Cosine Similarity
* Matplotlib

---

## 📁 Dataset

Resume Dataset (Kaggle)
Link :https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset
The dataset contains:

* Resume text (unstructured data)
* Job category labels

---

## ⚙️ Process

1. **Data Loading & Cleaning**

   * Removed missing values
   * Cleaned resume text (lowercasing, removing special characters)

2. **Skill Extraction**

   * Extracted relevant skills using predefined keyword matching

3. **Text Vectorization**

   * Converted resume text and job description into numerical form using TF-IDF

4. **Similarity Calculation**

   * Used cosine similarity to compare resumes with the job description

5. **Skill Matching Score**

   * Calculated overlap between resume skills and required job skills

6. **Final Scoring**

   * Combined scores:

     * 70% text similarity
     * 30% skill match

7. **Candidate Ranking**

   * Ranked candidates based on final score

8. **Skill Gap Analysis**

   * Identified missing skills for each candidate

---

## 📈 Visualizations

* Top candidates ranking using bar chart

---

## 📊 Model Evaluation

* Resume similarity score
* Skill match score
* Final ranking score

---

## 🔍 Insights

* Candidates with matching skills and relevant experience rank higher
* Skill gaps help identify areas for improvement
* The system provides quick and consistent resume screening

---

## 💼 Business Use

* Automates resume screening process
* Reduces recruiter workload
* Speeds up candidate shortlisting
* Improves hiring efficiency
* Helps identify best-fit candidates quickly

---

## 🚀 Conclusion

This project demonstrates how Natural Language Processing (NLP) and similarity-based machine learning techniques can be used to build an intelligent resume screening system for real-world hiring scenarios.

