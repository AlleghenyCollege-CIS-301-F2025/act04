# Tutorial 02: Quick Web Deployment and Portfolio Development

CS301 Fall 2025: Activity 04

## ⏱️ Time Estimate: 15-20 minutes

**Goal**: Get your coffee shop dashboard online fast using copy-paste deployment methods!

## Objective

In this tutorial, you will:

* Deploy your interactive coffee dashboard to the web using GitHub Pages
* Create a simple portfolio landing page
* Share your work with a public URL
* Learn the basics of web hosting for data science

## Why Web Deployment Matters

Web deployment transforms your local analysis into:

1. **📋 Portfolio Pieces**: Showcase your skills to employers
2. **🔗 Shareable Resources**: Let others interact with your findings  
3. **🌐 Professional Presence**: Build your online data science brand
4. **📱 Accessible Applications**: Works on any device with internet

## 🚀 Quick Deployment with GitHub Pages

**We'll use GitHub Pages - it's free, fast, and perfect for portfolios!**

## Step 1: ⚡ Create Your Portfolio Landing Page

**COPY & PASTE:** Create/update your `index.qmd` file in the main project folder:

Note: the four quotes in the code block are intentional to start and end a markdown section within Quarto. You copy all the text between the four quotes below (top quotes and bottom queotes, excluding these lines).

Note: Please be sure of the correct path to your interactive dashboard HTML file in the link below (`src/interactive_coffee_dashboard.html`). The path may need to be adjusted based on your project structure.


````markdown
---
title: "☕ Coffee Shop Sales Analytics Portfolio"
author: "Your Name Here"
date: "`r Sys.Date()`"
format:
  html:
    theme: cosmo
---

# Welcome to My Interactive Data Analytics Portfolio

This portfolio showcases interactive data visualization and business analytics using real coffee shop sales data.

## 📊 Interactive Coffee Shop Dashboard

Explore our comprehensive sales analytics dashboard featuring:

* **Real-time filtering** by customer type, location, and weather
* **Linked visualizations** that highlight related data points  
* **Business intelligence** summaries and performance metrics
* **Time-based analysis** of sales patterns throughout the day

[**🚀 View Interactive Dashboard →**](src/interactive_coffee_dashboard.html){.btn .btn-primary .btn-lg}

## 🛠️ Technologies Used

* **R & Quarto**: Data analysis and reproducible reporting
* **Plotly**: Interactive web-based visualizations  
* **HTML/CSS**: Professional web presentation
* **GitHub Pages**: Free web hosting and deployment

## 📈 Key Business Insights

The dashboard reveals important patterns in coffee shop operations:

* **Peak hours** drive the majority of daily revenue
* **Weather conditions** significantly impact customer behavior
* **Product categories** show distinct profitability patterns  
* **Location differences** suggest targeted marketing opportunities

---

**Contact**: your.email@example.com | **GitHub**: [Your GitHub Profile]

*Built with ❤️ and ☕ using modern data science tools*
````

## Step 2: ⚡ Quick GitHub Setup & Deploy

**COPY & PASTE these commands in your terminal:**

### 2.1: Initialize and Push to GitHub

```bash
# Navigate to your act_04 folder (whatever that is, actually).
cd /path/to/your/act_04

# Initialize git (if not done)
git init
git add .
git commit -m "Coffee shop analytics dashboard"

# Create GitHub repo and push (replace USERNAME with yours GitHub handle)
git remote add origin https://github.com/USERNAME/act_04.git  
git branch -M main
git push -u origin main
```

### 2.2: Render Your Website

```bash
# Render the entire website
quarto render

# Add the generated docs folder
git add docs/
git commit -m "Add rendered website"
git push
```

### 2.3: Enable GitHub Pages

1. Go to your GitHub repository online
2. Click **Settings** tab  
3. Scroll to **Pages** section
4. Select **Deploy from branch**
5. Choose **main** branch and **/ docs** folder
6. Click **Save**

**🎉 Your site will be live at: `https://USERNAME.github.io/act_04`** (or whatever the sute was, actually)

## Step 3: Test Your Live Website

Visit your live URL and verify:

* ✅ Homepage loads correctly
* ✅ Interactive dashboard is accessible  
* ✅ All interactive features work online
* ✅ Mobile-friendly responsive design

## 🔧 Quick Troubleshooting

**Problem**: Site shows 404 error  
**Solution**: Make sure you selected the **docs** folder in GitHub Pages settings

**Problem**: Interactive elements don't work  
**Solution**: Check that all files rendered correctly and no local file paths exist

**Problem**: Dashboard looks broken  
**Solution**: Verify the data file path in your Quarto document: `../data/coffee_shop_sales.csv`

## 🏆 Tutorial 2 Complete

**🎉 Congratulations! You've successfully:**

* ✅ Built an interactive coffee shop analytics dashboard
* ✅ Created a professional portfolio landing page
* ✅ Deployed your work to the web using GitHub Pages
* ✅ Made your analysis accessible to anyone with internet

**📋 Your Deliverables:**

* Interactive dashboard: `https://USERNAME.github.io/act_04/src/interactive_coffee_dashboard.html`
* Portfolio homepage: `https://USERNAME.github.io/act_04`
* Professional web presence for your data science work

## 🔗 Share Your Work

**Add these URLs to:**

* Your resume under "Projects" or "Portfolio"
* LinkedIn profile experience or featured section
* GitHub profile README
* Class discussion forums
* Social media (optional)

## 💭 Final Reflection

**Consider these questions for your written reflection:**

* How does having your work online change its impact?
* What business insights did your interactive dashboard reveal?
* How might you apply these techniques to other data analysis projects?
* What improvements would you make given more time?

---

**🌟 Excellent work! You've created a professional data science portfolio piece that showcases modern interactive visualization skills!**

*Time to update that resume and show off your new web development skills! 🚀*