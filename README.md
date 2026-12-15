# Ice-Hockey-Dashboard


New York Rangers — Player & Team Performance Analytics Dashboard


Short Description

An end-to-end sports analytics project combining SQL data modeling with an interactive Power BI dashboard to evaluate New York Rangers player efficiency, positional contributions, defensive physicality, and shot patterns across an 82-game season.

Tech Stack

• Database & Data Modeling: SQL (MySQL / SQL Server) — data cleaning, positional segmentation (Forwards, Defenders), and performance tier classification (high performer, average performer, low performer)
• ETL & Data Transformation: Power Query — custom conditional ranking columns, calculated per-game ratios (hits_per_match), and data type standardization (built completely without DAX)
• Data Visualization & BI: Microsoft Power BI Desktop — multi-page interactive reporting, Tile & Button Slicers, KPI cards, Combo Charts, and dynamic cross-filtering

Data Source

The underlying New York Rangers season dataset was generated using ChatGPT, imported into SQL (newyork_rangers_analysis) for cleaning, querying, and segmentation, and then connected to Power BI:
• players_performance: Roster-wide metrics including games played, goals scored, goals per game, positions, and performance tier labels.
• forwards & defenders: Position-specific tables tracking offensive shot volume, shooting accuracy, blocked shots, hits delivered, and fouls.
• shots & mnewyork_season_analysis: Granular shot-type breakdowns (wrist, slap, backhand, and rebound shots) and overall team season trends.

Features & Highlights


Business Problem

Coaching staff and team analysts often struggle to evaluate player value using raw totals alone—high goal totals can mask low shooting efficiency, while defensive contributions like blocked shots and physical hits are easily overlooked when comparing forwards and defenders side-by-side.

Goal of the Dashboard

To provide an intuitive, self-service analytics tool that allows coaches, scouts, and analysts to:
• Instantly segment the roster by position (C, LW, RW, D) and performance tier (High, Average, Low) with one click.
• Compare individual scoring efficiency (goals_per_game) against overall workload (games_played).
• Break down shot selection and defensive physicality across distinct positional groups.

Walkthrough of Key Visuals

• Page 1 — Players Performance Overview:
	• Interactive Tier Slicers: Button slicers allowing instant filtering across high performer, average performer, and low performer groups.
	• KPI Summary Cards: Dynamic cards tracking total games played (1,240), total goals (259), and team-wide average goals per game (0.20).
	• Roster Table & Combo Chart: A ranked player table paired with a Line and Clustered Column Chart comparing games_played and goals_scored against the goals_per_game trend line.
• Page 2 — Defenders Analysis:
	• Defensive & Physical KPIs: Dedicated cards highlighting total blocked shots, hits delivered, and average hits per match (1.48).
	• Physicality & Shooting Comparison: A Clustered Column Chart comparing defensive workload across all six defenders alongside a detailed stats table.
• Page 3 — Forwards Analysis:
	• Positional Button Slicers: One-click filtering between Centers (C), Left Wings (LW), and Right Wings (RW).
	• Player-Level Zoom Filtering: Clicking any player in the top table dynamically filters the bottom horizontal bar chart to isolate that individual player's shot attempts, shots on goal, blocked shots, missed shots, and goals.
• Page 4 — Shot Analysis:
	• Breakdown of shot types and shooting efficiency across the roster.

Business Impact & Key Insights

• Top-End Scoring Concentration: Elite wingers Artemi Panarin (49 goals, 0.60 goals/game) and Chris Kreider (39 goals, 0.48 goals/game) lead the roster in offensive efficiency, driving a significant share of total team scoring (259 goals).
• Positional Shot Volume: Forwards account for 217 of the team's 259 goals (83.8%) from 2,615 total shot attempts, underscoring the heavy reliance on top-line wingers for primary scoring.
• Defensive Workload Balance: Defenders average 1.48 hits per match, with clear role specialization between physical, shot-blocking defensemen (such as Jacob Trouba and K'Andre Miller) and puck-moving offensive defensemen (such as Adam Fox).
