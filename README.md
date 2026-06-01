[Ahrefs Keyword Explorer](https://apify.com/burbn/ahrefs-keyword-explorer?fpr=data)

# Ahrefs Keyword Research 🔍

Extract **Ahrefs keyword metrics** (Ahrefs API) and export clean, structured keyword research results including search volume, clicks, CPC, keyword difficulty, global search volume, and traffic potential.

This actor is built for:

- SEO keyword research & analysis 📈
- Content planning & topic ideation ✍️
- PPC / Google Ads campaign planning 💰
- Competitive keyword research 🧠
- Niche research & keyword discovery 🎯

---

## 📌 Table of Contents

- ✨ Features
- 🎯 Use Cases
- ⚡ Quick Start
- 🧾 Input Parameters
- 📤 Output
- 🧩 Dataset Views (Table View)
- ❓ FAQ
- 🔎 SEO Keywords

---

## ✨ Features

- **🔑 Ahrefs keyword metrics**

- Get accurate keyword data powered by Ahrefs — one of the most trusted SEO data providers
- **📊 Search volume & clicks**

- Monthly search volume and estimated clicks for any keyword
- **💰 CPC data**

- Cost-per-click values for PPC and ad planning
- **🎯 Keyword difficulty**

- Ahrefs Keyword Difficulty (KD) score to estimate ranking difficulty
- **🌍 Global search volume**

- Worldwide search volume across all countries
- **🚀 Traffic potential**

- Estimated traffic potential beyond just search volume
- **🌐 200+ countries supported**

- Localized keyword data for over 200 countries and regions
- **📝 Multiple keywords in one run**

- Research multiple keywords in a single actor run — no need for separate runs
- **🧼 Clean structured dataset**

- Ready for SEO dashboards, spreadsheets, or automation workflows

---

## 🎯 Use Cases

| Use Case | What you can do | Why it helps |
| --- | --- | --- |
| 📈 SEO keyword research | Analyze keyword difficulty & search volume | Find easy-to-rank keywords with high volume |
| ✍️ Content strategy | Discover traffic potential for topics | Plan content that drives the most organic traffic |
| 💰 PPC planning | Evaluate CPC for keywords | Estimate ad spend and prioritize profitable keywords |
| 🧠 Competitive research | Compare keyword difficulty across niches | Find keyword opportunities competitors are missing |
| 🌍 International SEO | Get localized data for 200+ countries | Plan multilingual and multi-region SEO campaigns |
| 🚀 Traffic estimation | Use traffic potential metrics | Focus on keywords that bring the most real clicks |

---

## ⚡ Quick Start

### Single keyword

```
{
  "keywords": ["free ai image generator"],
  "country": "us"
}
```

### Multiple keywords

```
{
  "keywords": [
    "best laptops 2024",
    "digital marketing",
    "free ai image generator",
    "how to start a blog"
  ],
  "country": "us"
}
```

### Tips for better results

- Use clear, specific keywords e.g. `"best gaming laptop"`, `"ai image generator"`
- Research multiple related keywords in one run for efficiency
- Try different countries to compare search demand globally
- Start with your main seed keywords, then expand to long-tail variations

---

## 🧾 Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `keywords` | Array of Strings | ✅ | - | List of keywords to research. You can enter one or more keywords. |
| `country` | String (Select) | ❌ | `us` | Country for localized keyword data. Select from 200+ supported countries. |

### Supported Countries (200+)

The actor supports all major markets including:

- **North America**: 🇺🇸 United States, 🇨🇦 Canada, 🇲🇽 Mexico
- **Europe**: 🇬🇧 United Kingdom, 🇩🇪 Germany, 🇫🇷 France, 🇪🇸 Spain, 🇮🇹 Italy, 🇳🇱 Netherlands, 🇵🇱 Poland, 🇸🇪 Sweden, and more
- **Asia**: 🇮🇳 India, 🇯🇵 Japan, 🇰🇷 South Korea, 🇮🇩 Indonesia, 🇹🇭 Thailand, 🇻🇳 Vietnam, 🇵🇭 Philippines, and more
- **Oceania**: 🇦🇺 Australia, 🇳🇿 New Zealand
- **South America**: 🇧🇷 Brazil, 🇦🇷 Argentina, 🇨🇴 Colombia, 🇨🇱 Chile, and more
- **Middle East & Africa**: 🇦🇪 UAE, 🇸🇦 Saudi Arabia, 🇿🇦 South Africa, 🇳🇬 Nigeria, 🇪🇬 Egypt, and more

---

## 📤 Output

Each dataset item represents **one keyword** with its Ahrefs metrics.

### 🧾 Output fields

| Field | Type | Description |
| --- | --- | --- |
| `keyword` | String | The keyword that was analyzed |
| `searchVolume` | Number | Monthly search volume for the keyword in the selected country |
| `clicks` | Number | Estimated monthly clicks from search results |
| `cpc` | Number | Cost-per-click value in USD |
| `difficulty` | Number | Ahrefs Keyword Difficulty score (0–100) |
| `globalSearchVolume` | Number | Total worldwide search volume across all countries |
| `trafficPotential` | Number | Estimated traffic potential based on top-ranking pages |

### 📊 Sample output

```
{
  "keyword": "free ai image generator",
  "searchVolume": 124000,
  "clicks": 84600,
  "cpc": 0.5,
  "difficulty": 81,
  "globalSearchVolume": 450000,
  "trafficPotential": 195000
}
```

---

## 🧩 Dataset Views (Table View)

This actor includes clean, organized dataset table views:

- **📊 Keywords Overview**

- All metrics at a glance: keyword, search volume, clicks, CPC, difficulty, global volume, traffic potential
- **🎯 SEO Metrics**

- SEO-focused view: keyword difficulty, search volume, clicks, traffic potential
- **💰 PPC Metrics**

- Advertising-focused view: CPC, search volume, clicks, global search volume
- **📋 Complete Data**

- All available fields in one comprehensive table

---

## ❓ FAQ

### **Q1: How is Ahrefs Keyword Difficulty (KD) calculated?**

Ahrefs Keyword Difficulty is a score from **0 to 100** that estimates how hard it would be to rank in the top 10 of Google for a keyword. A lower score means easier to rank.

- **0–10**: Easy — new sites can rank
- **11–30**: Medium — needs some backlinks
- **31–70**: Hard — needs significant authority
- **71–100**: Super hard — very competitive

### **Q2: What is "Traffic Potential"?**

Traffic potential estimates the total organic traffic you could get by ranking for a keyword. It looks at the top-ranking page and sums up all the keywords it ranks for — giving a more realistic traffic estimate than search volume alone.

### **Q3: Can I research multiple keywords in one run?**

Yes! This actor supports **multiple keywords** in a single run. Just add all your keywords to the `keywords` array. Each keyword is analyzed separately and all results are saved to the dataset.

### **Q4: What's the difference between "Search Volume" and "Clicks"?**

- **Search Volume**: total number of monthly searches for a keyword
- **Clicks**: estimated number of clicks on search results — this is often lower than search volume because some searches don't result in clicks (example: featured snippets, knowledge panels)

### **Q5: What's the difference between "Search Volume" and "Global Search Volume"?**

- **Search Volume**: monthly searches in the selected country only (e.g. US)
- **Global Search Volume**: total monthly searches across **all countries worldwide**

### **Q6: Which countries are supported?**

This actor supports **200+ countries and regions**. Select your target country from the dropdown in the input settings.

### **Q7: How accurate is the CPC data?**

CPC values are based on Ahrefs data and represent the average cost-per-click for Google Ads. Actual CPC may vary based on ad quality, competition, and bid strategy.

---

## 🔎 SEO Keywords

Ahrefs keyword research, Ahrefs keyword difficulty, Ahrefs keyword data, Ahrefs search volume, Ahrefs CPC, Ahrefs traffic potential, keyword research tool, keyword difficulty checker, keyword analysis, keyword finder, keyword explorer, SEO keyword research, search volume checker, keyword search volume, keyword CPC checker, keyword metrics, keyword data extractor, keyword scraper, SEO analysis tool, SEO keyword tool, keyword difficulty score, global search volume, organic traffic estimator, traffic potential checker, long tail keyword finder, keyword ideas, keyword suggestions, PPC keyword research, Google Ads keyword research, content strategy keywords, competitive keyword analysis, keyword research API, Apify keyword research, Apify Ahrefs actor, Ahrefs API, Ahrefs scraper, Ahrefs data extractor, best keyword research tool, free keyword research, keyword research automation, bulk keyword research, keyword research for SEO, keyword research for content, keyword research for PPC, keyword planner alternative, Ahrefs alternative, SEO automation, keyword data API.

If this actor is useful in your workflow, please **leave a rating or star on Apify** so others can discover it. ⭐