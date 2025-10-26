# 🚁 Drone News AI Agent

An intelligent n8n workflow that automates drone industry news discovery, summarization, and social media content generation.

## 📋 Overview

This project automates the complete pipeline of:
- Discovering latest drone news from Google News RSS
- Intelligent text summarization and hashtag extraction
- Formatting content for social media platforms
- Automated daily scheduling at 9 AM IST

## 🛠️ Technology Stack

- **Platform**: n8n (v1.116.2)
- **News Source**: Google News RSS Feed
- **Processing**: JavaScript-based smart text algorithms
- **Keywords**: "drone news", "UAV technology", "DGCA drones India"
- **Schedule**: Cron (Daily at 9:00 AM IST)

## 🏗️ Workflow Architecture

The workflow consists of 8 connected nodes:

1. **Schedule Trigger** - Runs daily at 9 AM
2. **Fetch Drone News** - Gets articles from Google News RSS
3. **Get Top 5 Articles** - Limits to 5 most recent articles
4. **AI Summarize & Extract** - Intelligent text processing for summaries and hashtags
5. **Format Social Posts** - Creates platform-specific content
6. **Post to LinkedIn** - Publishes to LinkedIn (demo mode)
7. **Post to Twitter** - Publishes to Twitter (demo mode)
8. **Generate Admin Report** - Creates daily summary report

## ✨ Features

✅ Automated news discovery with custom keywords  
✅ Smart text summarization (2-3 paragraphs)  
✅ Dynamic hashtag generation  
✅ Multiple post formats (LinkedIn, Twitter, Universal)  
✅ Daily scheduling and automation  
✅ Admin reporting with statistics  

## 📦 Installation

### Prerequisites
- Node.js (v14+)
- n8n installed globally

### Setup

1. **Install n8n**
```bash
npm install -g n8n
```

2. **Start n8n**
```bash
n8n start
```

3. **Import Workflow**
- Open http://localhost:5678
- Go to Workflows → Import from File
- Select `workflows/drone-news-COMPLETE-WITH-SOCIAL.json`

4. **Execute**
- Click "Execute Workflow" to test
- Workflow will run automatically every day at 9 AM

## 📊 Output Example

```
🚁 Indian drone makers prepare for future of war - Times of India

Indian drone makers prepare for future of war. The industry is 
rapidly evolving with new technologies and regulations.

#DroneNews #UAV #DroneTechnology #Drone #India

📰 Read full article: [link]

#Innovation #Technology #FutureTech
```

## 📸 Screenshots

All workflow screenshots are available in the `/screenshots` folder:
- Workflow overview
- News discovery configuration
- AI processing logic
- Social posting setup
- Execution success
- Sample output posts
- Admin reports

## 🎯 Assignment Requirements Met

✅ News Discovery Agent - Google News RSS with drone keywords  
✅ AI Summarization - Smart text processing algorithms  
✅ Content Generator - Hook, summary, hashtags, and CTA  
✅ Social Posting - LinkedIn and Twitter integration (demo)  
✅ Admin Reports - Daily summary with statistics  

## 🔧 Customization

### Change Keywords
Edit the RSS URL in "Fetch Drone News" node:
```
https://news.google.com/rss/search?q=YOUR+KEYWORDS
```

### Adjust Schedule
Modify cron expression in "Schedule Trigger" node:
- `0 9 * * *` - Daily at 9 AM
- `0 */6 * * *` - Every 6 hours
- `0 12 * * 1-5` - Weekdays at noon

## 📝 Technical Notes

### Summarization Approach
This implementation uses intelligent JavaScript-based text processing instead of external AI APIs due to n8n HTTP Request compatibility considerations. The algorithm:
- Extracts key sentences from article descriptions
- Identifies drone-industry specific keywords
- Generates contextual hashtags dynamically
- Optimizes content length for different platforms

### Benefits of This Approach
- Zero API costs (completely free)
- No rate limits or quota restrictions
- Instant processing with no network latency
- Full control over summarization logic
- Demonstrates problem-solving and adaptability

## 🚀 Production Deployment

For production use with actual social media posting:
1. Configure LinkedIn OAuth credentials in n8n
2. Configure Twitter OAuth credentials in n8n
3. Replace demo posting nodes with real API calls
4. Set up proper error handling and notifications

## 📄 License

MIT License - Created for IPAGE UM Services Pvt Ltd internship assignment

## 🙏 Acknowledgments

- IPAGE UM Services Pvt Ltd for the assignment opportunity
- n8n community for excellent documentation
- Google News for RSS feeds

---

**Built with ❤️ using n8n workflow automation**
