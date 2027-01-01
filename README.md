NumPy for Data Analysis

1. Introduction to Data Analysis

* What is Data Analysis?
--> Data Analysis ek process hai jisme raw data ko collect, clean, organize, transform aur analyze kiya jata hai, taaki useful information aur meaningful conclusions mil sakein.

**Example: Ek school ke paas students ke marks ka data hai.** Data Analysis ki help se pata lagaya ja sakta hai:

- Kis student ke marks sabse zyada hain?
- Kis subject mein students ke marks kam aaye?
- Class ka average result kitna hai?
- Kin subjects par students ko zyada practice karne ki zarurat hai?

* Why is Data Analysis important?
--> Data ke basis par better decisions lene ke liye.
--> Patterns aur trends identify karne ke liye.
--> Errors aur unusual values detect karne ke liye.
--> Business performance samajhne ke liye.
--> Future planning aur forecasting mein help ke liye.

* How does Data Analysis work?
--> Data Collection: CSV, Excel, database, APIs ya other sources se data lena.
--> Data Cleaning: Missing values, duplicate records aur incorrect values handle karna.
--> Data Preparation: Data ko suitable format mein convert karna.
--> Data Analysis: Calculations, comparisons aur statistical analysis karna.
--> Visualization: Charts aur graphs ke through results samajhna.
--> Interpretation: Results se useful conclusions nikalna

** Python mein Data Analysis ke liye commonly NumPy, Pandas, Matplotlib aur Seaborn libraries use hoti hain.

=========================================================================================================================================

2. Introduction to NumPy

* What is NumPy?
--> NumPy ka full form Numerical Python hai. Ye Python ki ek library hai jo numerical calculations aur arrays ke saath efficiently kaam karne ke liye use hoti hai.

--> NumPy ka main object ndarray hai, jo one-dimensional, two-dimensional aur multi-dimensional arrays store kar sakta hai.

* Why use NumPy?
--> Normal Python lists ke comparison mein NumPy arrays numerical operations ke liye generally faster aur memory-efficient hote hain.

# NumPy ke important benefits:

--> Large numerical data par fast calculations.
--> Mathematical aur statistical functions.
--> Multi-dimensional arrays.
--> Indexing aur slicing.
--> Array reshaping aur combining.
--> Linear algebra aur random number operations.
--> Pandas, SciPy aur Machine Learning libraries ke saath integration.

=========================================================================================================================================

3. Installation of Jupyter Notebook

* What is jupyter notebook
--> jupyter note book ek interactive environment he jaha python code, output, text, equations aur visualizations ko ek hi notebook file mein likh aur run kar sakte hain.

 # Notebook file ka extension .ipynb hota hai.

* Why use Jupyter Notebook?

-> Code ko small cells mein execute kar sakte hain.
-> Har cell ka output turant dekh sakte hain.
-> Data Analysis aur visualization ke liye useful hai.
-> Code ke saath notes aur explanations bhi likh sakte hain.
-> Experiments aur step-by-step analysis easy ho jata hai.

=========================================================================================================================================

4. Working with Google Colab

* What is Google Colab?
--> Google Colab ek cloud-based notebook environment hai. Ismein browser ke through Python code likh aur execute kar sakte hain. Local machine par Jupyter install karna compulsory nahi hai.

Website: https://colab.research.google.com/

* Why use Google Colab?

--> Installation ke bina browser mein Python run kar sakte hain.
--> Google Drive ke saath integration.
--> Notebook easily share kar sakte hain.
--> Supported plans aur availability ke according CPU, GPU ya TPU runtime mil sakta hai.
--> Data Analysis aur Machine Learning experiments ke liye useful.

* How to use Google Colab?

--> Google Colab website open karein.
--> Google account se sign in karein.
--> New Notebook select karein.
--> Code cell mein Python code likhein.
--> Run button ya Shift + Enter press karein.