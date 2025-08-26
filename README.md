# Viborg FF VIP-Guldmenu Data Analysis

## 📊 Project Overview

This project analyzes Viborg FF's VIP-Guldmenu utilization to optimize guest participation and enhance the commercial department's revenue potential. The analysis combines machine learning and data analysis methods to identify key factors affecting guest participation and engagement.

## 🎯 Problem Statement

Viborg FF faces challenges in optimizing their VIP-Guldmenu product utilization, leading to lost revenue, suboptimal customer experience, and reduced loyalty among VIP guests. The project aims to develop data-driven prediction models to optimize utilization rates and improve the value proposition.

## 📋 Research Question

*How can Viborg FF apply data-driven prediction models to optimize Guldmenu utilization rates and streamline the value proposition? How can these models contribute to improving customer experience, strengthening customer loyalty, and increasing the club's economic potential through a more targeted and proactive approach?*

## 🛠️ Methodology

The project employs a pragmatic approach combining qualitative and quantitative data:

- **Data Sources**: Superstats.dk, DMI.dk, and empirical data from Viborg FF
- **Analysis Methods**: Ridge Regression, Lasso Regression, and Best Subset Selection
- **Framework**: CRISP-DM (Cross-Industry Standard Process for Data Mining)
- **Evaluation Metrics**: MSE, RMSE, and R² with and without selected outliers

## 📁 Project Structure

```
├── README.md                 # Project documentation
├── data/                     # Data files
│   └── guld.xlsx            # Primary dataset (271 observations, 2007-2024)
├── analysis/                 # Analysis files
│   └── exam1 (1).qmd        # Main analysis document (Quarto)
├── output/                   # Generated outputs
│   └── exam1 (2).pdf        # Final report (PDF)
└── src/                      # Source code (if applicable)
```

## 🔍 Key Findings

### Factors Affecting VIP Participation:

1. **Weather Conditions**: Rain, wind, and poor visibility reduce VIP participation
2. **Team Performance**: Cumulative wins and better placement positively correlate with VIP participation
3. **Time of Day**: Games before 4 PM, especially on weekends, reduce VIP participation
4. **TV Streaming**: Games streamed on TV3 Sport reduce VIP participation
5. **Atmosphere**: High spectator numbers create a lively atmosphere attractive to VIP members
6. **Holiday Periods**: Winter holidays have positive effects, while summer holidays reduce participation

### Model Performance:
- **R² Score**: 46%
- **Error Rate**: 21%
- **Moderate performance** due to the social nature of the problem

## 🎯 Recommendations

### Facility Improvements:
- Enhanced coverage, comfortable VIP lounges, and rain protection
- Offer raincoats, umbrellas, or warm drinks
- Arrange indoor networking activities for VIP customers

### Strategic Initiatives:
- Share team successes online to keep VIP members engaged
- Offer exclusive content and activities during lower sporting performance
- Move game times to later in the day to increase participation
- Introduce family-friendly VIP packages for early weekend games
- Improve stadium experience with exclusive VIP benefits
- Install large screens showing instant replays and multiple viewing angles

## 📊 Data Sources

- **Primary Data**: Viborg FF internal dataset (guld.xlsx)
- **Secondary Data**: 
  - Superstats.dk (match statistics and results)
  - DMI.dk (weather data)
  - Viborg Municipality (school holiday information)

## 🛠️ Technical Stack

- **R Programming**: Primary analysis language
- **Quarto**: Document generation and reporting
- **Packages**: tidyverse, glmnet, leaps, boot, car, rvest, httr
- **Data Processing**: Web scraping, API integration, data cleaning

## 👥 Authors

- Hajer Boussetta Ep Abid
- Amin El Khadir
- Saleh Mahmoud Aowiti
- Mustafe Abdirahman Olhaye
- Ziaur Rahman

## 📅 Project Period

December 2024 - Winter Examination

## 📄 License

This project is part of an academic examination and is intended for educational purposes.

## 🔗 Related Links

- [Viborg FF Official Website](https://www.vff.dk)
- [Superstats.dk](https://www.superstats.dk)
- [DMI.dk](https://www.dmi.dk)

---

*This analysis provides Viborg FF with practical approaches to optimize VIP ticket sales. Further collaboration focusing on data quality, standardization, and new factors can strengthen optimization and support data-driven strategies for increased VIP participation and ticket sales.*
