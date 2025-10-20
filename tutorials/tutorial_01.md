# Tutorial 01: Interactive Controls and Dynamic Visualizations

CS301 Fall 2025: Activity 04

Welcome to the world of interactive data visualizations! In this tutorial, you'll create a dynamic coffee shop sales dashboard that responds to user controls and allows real-time data exploration.

## ⏱️ Time Estimate: 35 minutes

**Strategy**: Copy and paste the provided code blocks to build your interactive dashboard quickly!

## Objective

In this tutorial, you will:

* Build interactive visualizations with user controls
* Create dynamic filtering and data selection mechanisms  
* Implement linked plots that respond to user interactions
* Work with real business data (coffee shop sales)
* Learn modern web-based visualization techniques

## What Makes Visualizations Interactive?

Interactive visualizations allow users to:

1. **Filter data** in real-time with dropdowns and checkboxes
2. **Adjust parameters** using sliders and input fields
3. **Drill down** into specific data subsets
4. **Compare** different variables dynamically
5. **Explore** relationships through linked brushing and selection

## Step 1: Install Required Packages
This code needs several R packages for interactivity and visualization. In case you have not installed them yet, run the following code in your R console.

**⚡ COPY & PASTE this code block into your R console:**

```r
# Install required packages (run this once in RStudio's console)
install.packages(c(
  "plotly",          # Interactive plots
  "DT",              # Interactive data tables  
  "crosstalk",       # Linked brushing between widgets
  "dplyr",           # Data manipulation
  "ggplot2",         # Static plots (converted to interactive)
  "readr"            # Reading CSV files
))
```

## Step 2: Understanding Our Dataset

We'll work with a coffee shop sales dataset (`coffee_shop_sales.csv`) that contains:

* **Sales transactions** from a week of coffee shop operations
* **Product information** (coffee, tea, pastries, sandwiches)
* **Customer demographics** (age, customer type)
* **Environmental factors** (weather, temperature)
* **Business metrics** (price, quantity, satisfaction ratings)

**Variables include:**

- `date` - Transaction date
- `hour` - Hour of day (7-16)
- `product_category` - Coffee, Tea, Pastry, Sandwich, etc.
- `product_name` - Specific product
- `price` - Item price
- `quantity` - Items sold
- `customer_age` - Customer age
- `customer_type` - Student, Regular, Premium
- `location` - Downtown, University, Suburbs
- `weather` - Sunny, Cloudy, Rainy
- `satisfaction_rating` - 1-5 rating

## Step 3: Create Your Interactive Coffee Shop Dashboard

**⚡ COPY & PASTE:** Create a new file called `interactive_coffee_dashboard.qmd` in the `src/` folder. Copy the ENTIRE code block below:

Note: the four quotes in the code block are intentional to start and end a markdown section within Quarto. You copy all the text between the four quotes below (top quotes and bottom queotes, excluding these lines).

````markdown
---
title: "☕ Interactive Coffee Shop Sales Dashboard"  
author: "Your Name Here"
date: "`r Sys.Date()`"
format: 
  html:
    theme: cosmo
    toc: true
    toc-float: true
    code-fold: true
    code-summary: "Show/Hide Code"
    page-layout: full
editor: visual
---

```{r setup, include=FALSE}
# Load required libraries
library(plotly)
library(DT)
library(crosstalk)
library(dplyr)
library(ggplot2)
library(readr)
library(lubridate)

# Set default options
knitr::opts_chunk$set(
  echo = TRUE, 
  warning = FALSE, 
  message = FALSE,
  fig.width = 10,
  fig.height = 6
)

# Load and prepare the coffee shop data
coffee_data <- read_csv("../data/coffee_shop_sales.csv")

# Enhance the data with calculated fields
coffee_enhanced <- coffee_data %>%
  mutate(
    date = as.Date(date),
    day_name = weekdays(date),
    revenue = price * quantity,
    time_period = case_when(
      hour >= 7 & hour <= 9 ~ "Morning Rush",
      hour >= 10 & hour <= 14 ~ "Midday", 
      hour >= 15 & hour <= 16 ~ "Afternoon"
    ),
    price_category = case_when(
      price <= 3.50 ~ "Budget",
      price <= 6.00 ~ "Standard",
      TRUE ~ "Premium"
    ),
    customer_segment = paste(customer_type, "-", location),
    weather_temp_combo = paste(weather, "(", temperature, "°F)")
  )
```

## 📊 Interactive Data Explorer

**⚡ COPY & PASTE:** Start with this interactive table for data exploration:

```{r interactive-table}
DT::datatable(
  coffee_enhanced %>% 
    select(date, hour, product_category, product_name, price, quantity, 
           revenue, customer_type, location, weather, satisfaction_rating),
  caption = "☕ Interactive Coffee Shop Sales Data Explorer",
  options = list(
    scrollX = TRUE,
    pageLength = 10,
    searchHighlight = TRUE,
    columnDefs = list(list(className = 'dt-center', targets = 3:10))
  ),
  filter = 'top',
  rownames = FALSE
) %>%
  DT::formatRound(columns = c('price', 'revenue', 'satisfaction_rating'), digits = 2) %>%
  DT::formatStyle(
    'revenue',
    background = styleColorBar(coffee_enhanced$revenue, 'lightgreen'),
    backgroundSize = '100% 90%',
    backgroundRepeat = 'no-repeat',
    backgroundPosition = 'center'
  ) %>%
  DT::formatStyle(
    'satisfaction_rating', 
    background = styleColorBar(coffee_enhanced$satisfaction_rating, 'lightblue'),
    backgroundSize = '100% 90%',
    backgroundRepeat = 'no-repeat',
    backgroundPosition = 'center'
  )
```

## 💰 Sales Performance Scatter Plot

**⚡ COPY & PASTE:** Interactive plot showing price vs satisfaction with sales volume:

```{r sales-scatter}
# Create the sales performance plot
p1 <- ggplot(coffee_enhanced, 
             aes(x = price, 
                 y = satisfaction_rating,
                 color = customer_type,
                 size = revenue,
                 text = paste("Product:", product_name,
                             "<br>Price: $", price,
                             "<br>Satisfaction:", satisfaction_rating,
                             "<br>Revenue: $", round(revenue, 2),
                             "<br>Customer:", customer_type,
                             "<br>Location:", location,
                             "<br>Time:", paste(hour, ":00")))) +
  geom_point(alpha = 0.7) +
  labs(
    title = "☕ Price vs Customer Satisfaction (Interactive)",
    subtitle = "Hover for details • Size = Revenue • Color = Customer Type",
    x = "Price ($)",
    y = "Satisfaction Rating (1-5)",
    color = "Customer Type",
    size = "Revenue ($)"
  ) +
  theme_minimal() +
  theme(legend.position = "bottom") +
  scale_color_brewer(type = "qual", palette = "Set2")

# Convert to interactive plotly
ggplotly(p1, tooltip = "text") %>%
  config(
    displayModeBar = TRUE,
    displaylogo = FALSE,
    modeBarButtonsToRemove = c("autoScale2d", "resetScale2d")
  ) %>%
  layout(
    hovermode = "closest",
    showlegend = TRUE
  )
```

## 🔗 Linked Interactive Visualizations

**⚡ COPY & PASTE:** These plots are linked - selecting data in one highlights it in the other:

```{r linked-plots}
# Create shared data for linking
shared_coffee <- SharedData$new(coffee_enhanced, key = ~paste(date, hour, product_name), group = "coffee")

# Plot 1: Hourly Sales Patterns
plot1 <- shared_coffee %>%
  plot_ly(
    x = ~hour,
    y = ~revenue, 
    color = ~location,
    text = ~paste("Time:", paste(hour, ":00"), 
                  "<br>Product:", product_name,
                  "<br>Revenue: $", round(revenue, 2),
                  "<br>Location:", location),
    hovertemplate = "%{text}<extra></extra>",
    type = "scatter",
    mode = "markers",
    marker = list(size = 8, opacity = 0.8)
  ) %>%
  layout(
    title = "⏰ Hourly Revenue by Location",
    xaxis = list(title = "Hour of Day", tickmode = "linear", tick0 = 7, dtick = 1),
    yaxis = list(title = "Revenue ($)")
  )

# Plot 2: Customer Satisfaction vs Price  
plot2 <- shared_coffee %>%
  plot_ly(
    x = ~satisfaction_rating,
    y = ~price,
    color = ~location, 
    text = ~paste("Product:", product_name,
                  "<br>Satisfaction:", satisfaction_rating,
                  "<br>Price: $", price,
                  "<br>Customer:", customer_type),
    hovertemplate = "%{text}<extra></extra>",
    type = "scatter",
    mode = "markers",
    marker = list(size = 8, opacity = 0.8)
  ) %>%
  layout(
    title = "😊 Satisfaction vs Price by Location",
    xaxis = list(title = "Satisfaction Rating"),
    yaxis = list(title = "Price ($)")
  )

# Display linked plots side by side
subplot(plot1, plot2, nrows = 1, shareY = FALSE, titleX = TRUE, titleY = TRUE) %>%
  layout(
    showlegend = TRUE,
    annotations = list(
      list(text = "🎯 Select points in either plot to see linked highlighting!",
           xref = "paper", yref = "paper", 
           x = 0.5, y = -0.1, showarrow = FALSE, font = list(size = 12))
    )
  ) %>%
  highlight(
    on = "plotly_selected",
    off = "plotly_doubleclick", 
    color = "red",
    opacityDim = 0.3
  )
```

## 🎛️ Dynamic Filtering Controls

**⚡ COPY & PASTE:** Interactive filters that update the visualization in real-time:

```{r dynamic-filters}
# Create filter controls using crosstalk
filter_select("customer_type", "👤 Customer Type:", shared_coffee, ~customer_type)
filter_select("location", "📍 Location:", shared_coffee, ~location) 
filter_select("weather", "🌤️ Weather:", shared_coffee, ~weather)
filter_slider("hour", "⏰ Hour Range:", shared_coffee, ~hour, width = "100%")
filter_slider("price", "💲 Price Range:", shared_coffee, ~price, width = "100%")

# Create a plot that responds to all the filters
shared_coffee %>%
  plot_ly(
    x = ~customer_age,
    y = ~revenue,
    color = ~product_category,
    size = ~quantity,
    text = ~paste("Product:", product_name, 
                  "<br>Customer Age:", customer_age,
                  "<br>Revenue: $", round(revenue, 2),
                  "<br>Quantity:", quantity,
                  "<br>Category:", product_category,
                  "<br>Time:", paste(hour, ":00")),
    hovertemplate = "%{text}<extra></extra>",
    type = "scatter",
    mode = "markers",
    marker = list(opacity = 0.8)
  ) %>%
  layout(
    title = "👥 Customer Age vs Revenue by Product Category",
    subtitle = "🎛️ Use the filters above to explore different data subsets",
    xaxis = list(title = "Customer Age"),
    yaxis = list(title = "Revenue ($)")
  )
```

## 📈 Business Intelligence Dashboard

**⚡ COPY & PASTE:** Summary statistics with interactive comparisons:

```{r business-dashboard}
# Create summary by product category
product_summary <- coffee_enhanced %>%
  group_by(product_category) %>%
  summarise(
    Items_Sold = sum(quantity),
    Total_Revenue = sum(revenue),
    Avg_Price = round(mean(price), 2),
    Avg_Satisfaction = round(mean(satisfaction_rating), 2),
    Customer_Count = n(),
    .groups = "drop"
  ) %>%
  arrange(desc(Total_Revenue))

# Interactive summary table
DT::datatable(
  product_summary,
  caption = "📊 Coffee Shop Performance by Product Category",
  options = list(
    dom = 't',
    pageLength = 10
  ),
  rownames = FALSE
) %>%
  DT::formatCurrency(columns = c("Total_Revenue", "Avg_Price"), currency = "$") %>%
  DT::formatStyle(
    'Total_Revenue',
    background = styleColorBar(product_summary$Total_Revenue, 'lightgreen')
  ) %>%
  DT::formatStyle(
    'Avg_Satisfaction', 
    background = styleColorBar(product_summary$Avg_Satisfaction, 'lightblue')
  )

# Revenue by category bar chart
plot_ly(
  data = product_summary,
  x = ~reorder(product_category, Total_Revenue),
  y = ~Total_Revenue,
  type = "bar",
  marker = list(color = "steelblue"),
  text = ~paste("$", round(Total_Revenue, 2)),
  textposition = "outside"
) %>%
  layout(
    title = "💰 Total Revenue by Product Category",
    xaxis = list(title = "Product Category"),
    yaxis = list(title = "Total Revenue ($)")
  )
```

## 🌤️ Weather Impact Analysis

**⚡ COPY & PASTE:** Explore how weather affects sales patterns:

```{r weather-analysis}
# Weather vs sales analysis
plot_ly(
  data = coffee_enhanced,
  x = ~temperature,
  y = ~revenue,
  color = ~weather,
  size = ~satisfaction_rating,
  text = ~paste("Weather:", weather,
                "<br>Temperature:", temperature, "°F",
                "<br>Revenue: $", round(revenue, 2),
                "<br>Product:", product_name,
                "<br>Satisfaction:", satisfaction_rating),
  hovertemplate = "%{text}<extra></extra>",
  type = "scatter",
  mode = "markers",
  marker = list(opacity = 0.7)
) %>%
  layout(
    title = "🌡️ Temperature vs Revenue by Weather Condition",
    subtitle = "Size represents customer satisfaction rating",
    xaxis = list(title = "Temperature (°F)"),
    yaxis = list(title = "Revenue ($)")
  )
```

## ⏰ Time-based Sales Patterns

**⚡ COPY & PASTE:** Analyze sales patterns throughout the day:

```{r time-patterns}
# Hourly sales summary
hourly_summary <- coffee_enhanced %>%
  group_by(hour, customer_type) %>%
  summarise(
    Total_Revenue = sum(revenue),
    Avg_Satisfaction = mean(satisfaction_rating),
    .groups = "drop"
  )

# Create animated time series
plot_ly(
  data = hourly_summary,
  x = ~hour,
  y = ~Total_Revenue,
  color = ~customer_type,
  type = "scatter",
  mode = "lines+markers",
  line = list(width = 3),
  marker = list(size = 8)
) %>%
  layout(
    title = "⏰ Hourly Revenue Patterns by Customer Type",
    xaxis = list(title = "Hour of Day", tickmode = "linear", tick0 = 7, dtick = 1),
    yaxis = list(title = "Total Revenue ($)"),
    hovermode = "x unified"
  )
```

## 🎯 Key Interactive Features Summary

Your coffee shop dashboard demonstrates several powerful interactive capabilities:

::: {.callout-tip}
## ✅ Interactive Elements You've Built

1. **📱 Hover Details**: Rich tooltips showing multiple business dimensions
2. **🔍 Zoom and Pan**: Click and drag to explore data regions
3. **🔗 Linked Brushing**: Selections highlight across multiple visualizations
4. **🎛️ Dynamic Filtering**: Real-time data subset controls
5. **📊 Business Intelligence**: Summary statistics and comparisons
6. **🌤️ Environmental Analysis**: Weather and temperature impact insights
7. **⏰ Time Series**: Hourly patterns and trends
:::

## 💡 Business Insights from Your Dashboard

Your interactive analysis reveals:

* **Peak Hours**: Morning and lunch rushes drive highest revenue
* **Customer Preferences**: Different customer types have distinct buying patterns  
* **Weather Impact**: Temperature and weather conditions affect sales
* **Product Performance**: Coffee generates the most revenue
* **Location Differences**: Downtown, University, and Suburban locations show unique patterns
* **Satisfaction Drivers**: Price and product type influence customer satisfaction

## 🏆 What You've Accomplished

Congratulations! You've built a professional-grade interactive business dashboard that includes:
* Real-time data filtering and exploration
* Multiple linked visualization types  
* Rich hover information and tooltips
* Business intelligence summaries
* Professional styling and layout
* Responsive design elements

````

## Step 4: ⚡ Render and Test Your Coffee Shop Dashboard

**⏱️ Final 5 minutes:**

1. Save your file as `interactive_coffee_dashboard.qmd` in the `src/` folder
2. Render the document:

   ```bash
   quarto render src/interactive_coffee_dashboard.qmd
   ```

3. Open the generated HTML file in your browser
4. Test the interactive features:
   * Hover over data points for details
   * Use the filtering controls to subset data
   * Select points in the linked plots to see highlighting
   * Explore different time periods and weather conditions

## 🚀 Optional Extensions (If Time Permits)

### Quick Enhancements:

**Add Weather Filter:**
```r
filter_select("weather_filter", "☀️ Weather:", shared_coffee, ~weather)
```

**Customer Age Groups:**
```r
coffee_enhanced %>% 
  mutate(age_group = cut(customer_age, breaks = c(0, 25, 35, 45, 100), 
                        labels = c("Young", "Adult", "Middle", "Senior")))
```

## 🔧 Quick Troubleshooting

**Problem**: Can't find the CSV file  
**Solution**: Make sure `coffee_shop_sales.csv` is in the `data/` folder

**Problem**: Interactive elements don't work  
**Solution**: Ensure all packages are installed: `plotly`, `DT`, `crosstalk`

**Problem**: Plots are empty  
**Solution**: Check that the data loaded correctly with `head(coffee_data)`

---

## 🎯 Tutorial 1 Complete!

**✅ You've successfully built:**
* Interactive data exploration table
* Linked scatter plots with brushing
* Dynamic filtering controls  
* Business intelligence dashboard
* Weather and time-based analysis

**⏭️ Next Step**: Complete Tutorial 02 to deploy your dashboard online and create a professional portfolio!

## 💭 Quick Reflection

**Think about:**
* How do interactive elements change data exploration?
* What business insights did the dashboard reveal?
* How could this approach apply to other datasets?

*Excellent work! Your interactive coffee shop dashboard is ready for the web! ☕📊*
