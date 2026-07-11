# Web-site-traffic-ananlysis
SourceSource
Website Traffic Analysis
-------------------------
Analyzes website traffic data and produces summary stats + charts.

USAGE:
    python traffic_analysis.py path/to/traffic.csv

Expected CSV columns (case-insensitive, common Google Analytics-style export):
    date            - e.g. 2026-07-01
    page            - page/URL visited, e.g. /home
    visitors        - unique visitors for that row
    pageviews       - total pageviews for that row
    source          - traffic source, e.g. Google, Direct, Facebook
    session_duration - seconds spent on the session (optional)
    bounced         - 1/0 or True/False, whether the session bounced (optional)

If no CSV path is given, the script generates realistic synthetic sample
data so you can see how it works before plugging in your real export.
"""

import sys
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt


# ---------------------------------------------------------------------------
# 1. LOAD DATA
# ---------------------------------------------------------------------------
def load_data(path=None):
    if path:
        df = pd.read_csv(path)
        df.columns = [c.strip().lower() for c in df.columns]
        df["date"] = pd.to_datetime(df["date"])
        return df
    return generate_sample_data()


def generate_sample_data(days=60):
    """Creates synthetic traffic data so the script is runnable standalone."""
    rng = np.random.default_rng(42)
    dates = pd.date_range(end=pd.Timestamp.today().normalize(), periods=days)
    pages = ["/home", "/blog", "/pricing", "/about", "/contact", "/signup"]
    sources = ["Google", "Direct", "Facebook", "Instagram", "Referral", "Email"]

    rows = []
    for d in dates:
        weekday_boost = 1.3 if d.dayofweek < 5 else 0.8
        for _ in range(rng.integers(15, 40)):
            page = rng.choice(pages, p=[0.35, 0.2, 0.15, 0.1, 0.1, 0.1])
            source = rng.choice(sources, p=[0.4, 0.25, 0.12, 0.08, 0.1, 0.05])
            visitors = max(1, int(rng.normal(20, 6) * weekday_boost))
            pageviews = visitors + rng.integers(0, 15)
            rows.append({
                "date": d,
                "page": page,
                "visitors": visitors,
                "pageviews": pageviews,
                "source": source,
                "session_duration": max(5, rng.normal(120, 45)),
                "bounced": rng.random() < 0.35,
            })
    return pd.DataFrame(rows)


# ---------------------------------------------------------------------------
# 2. ANALYSIS
# ---------------------------------------------------------------------------
def summarize(df):
    total_visitors = df["visitors"].sum()
    total_pageviews = df["pageviews"].sum()
    avg_session = df["session_duration"].mean() if "session_duration" in df else None
    bounce_rate = df["bounced"].mean() * 100 if "bounced" in df else None
    date_range = (df["date"].min().date(), df["date"].max().date())

    print("=" * 50)
    print("WEBSITE TRAFFIC SUMMARY")
    print("=" * 50)
    print(f"Date range        : {date_range[0]} to {date_range[1]}")
    print(f"Total visitors    : {total_visitors:,}")
    print(f"Total pageviews   : {total_pageviews:,}")
    if avg_session is not None:
        print(f"Avg session time  : {avg_session:.0f} seconds")
    if bounce_rate is not None:
        print(f"Bounce rate       : {bounce_rate:.1f}%")
    print()

    top_pages = df.groupby("page")["pageviews"].sum().sort_values(ascending=False)
    print("Top pages by pageviews:")
    print(top_pages.head(10).to_string())
    print()

    top_sources = df.groupby("source")["visitors"].sum().sort_values(ascending=False)
    print("Traffic by source:")
    print(top_sources.to_string())
    print()

    return top_pages, top_sources


# ---------------------------------------------------------------------------
# 3. VISUALIZATIONS
# ---------------------------------------------------------------------------
def plot_charts(df, top_pages, top_sources, output_path="traffic_report.png"):
    daily = df.groupby("date")[["visitors", "pageviews"]].sum()

    fig, axes = plt.subplots(2, 2, figsize=(14, 10))
    fig.suptitle("Website Traffic Report", fontsize=16, fontweight="bold")

    # Daily trend
    axes[0, 0].plot(daily.index, daily["visitors"], label="Visitors", linewidth=2)
    axes[0, 0].plot(daily.index, daily["pageviews"], label="Pageviews", linewidth=2, alpha=0.7)
    axes[0, 0].set_title("Daily Traffic Trend")
    axes[0, 0].legend()
    axes[0, 0].tick_params(axis="x", rotation=45)

    # Top pages
    top_pages.head(8).plot(kind="barh", ax=axes[0, 1], color="steelblue")
    axes[0, 1].set_title("Top Pages by Pageviews")
    axes[0, 1].invert_yaxis()

    # Traffic sources pie
    axes[1, 0].pie(top_sources, labels=top_sources.index, autopct="%1.1f%%", startangle=90)
    axes[1, 0].set_title("Traffic by Source")

    # Day-of-week pattern
    dow = df.copy()
    dow["weekday"] = dow["date"].dt.day_name()
    order = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
    dow_totals = dow.groupby("weekday")["visitors"].sum().reindex(order)
    dow_totals.plot(kind="bar", ax=axes[1, 1], color="coral")
    axes[1, 1].set_title("Visitors by Day of Week")
    axes[1, 1].tick_params(axis="x", rotation=45)

    plt.tight_layout()
    plt.savefig(output_path, dpi=150)
    print(f"Chart saved to: {output_path}")
    plt.show()


# ---------------------------------------------------------------------------
# MAIN
# ---------------------------------------------------------------------------
if __name__ == "__main__":
    csv_path = sys.argv[1] if len(sys.argv) > 1 else None
    if csv_path is None:
        print("No CSV path given — using generated sample data.\n")

    data = load_data(csv_path)
    pages, sources = summarize(data)
    plot_charts(data, pages, sources)