# wildfire-air-quality-tracker
Real-time air quality and wildfire activity tracker for global cities.

User selects a major global city (London, Mumbai, São Paulo, Sydney, Lagos, etc.) from a dropdown
App fetches current wildfire detections within 500km radius from NASA FIRMS + current AQI from OpenAQ
pandas aggregates: fire count, proximity to city centre, AQI trend over last 7 days
Structured summary sent to LLM with a prompt: "You are a risk analyst. Given these wildfire and air quality readings near [city], write a 3-paragraph plain-English risk briefing for city emergency planners"
Output: a risk-level badge (Low / Moderate / High / Extreme) + the AI-generated narrative + a simple map showing fire hotspots
