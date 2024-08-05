LavBot was designed with the goal of predicting financial market trends, specifically in relation to Apple, Inc. (AAPL) stocks. However, its functionality is extensible and can be applied to the analysis of other financial assets. This tool has been conceived with the aim of providing users with assistance that enables them to analyze and even predict market trends, thereby improving their decision-making when making financial investments.

The main challenge facing this project is the inherent volatility of the financial market and the need to predict price movements that can be influenced by a multitude of factors, including news and external events. To address this complexity, the tool is divided into two parts, each with a specific focus in terms of time horizon and data sources.

Long-Term Prediction:
This component of the bot is trained to predict the price trends of Apple stocks for the next 10 days. To achieve this, an extensive dataset has been used, covering the period from January 1, 2010, to the present. The choice of such a long period allows capturing long-term patterns and trends, providing a solid foundation for the predictions.

Since historical news data is not available for the entire period, this model relies exclusively on historical quantitative market data, such as opening prices, closing prices, highs, lows, and trading volumes. This data provides information on market evolution over time, enabling the identification of long-term trends.

Short-Term Prediction:
The second component of the tool focuses on making very short-term predictions, specifically for the next 30 minutes. This model is trained using more recent data, starting from May 3, 2024. The choice of this date is due to the availability of news data that can be analyzed to understand its immediate impact on stock prices.

Unlike the long-term model, this model incorporates sentiment analysis derived from recent financial news. The news is analyzed to determine the overall sentiment and its potential influence on the market. This information is integrated with market data to improve the accuracy of short-term predictions.

By combining these two approaches, the bot offers both long-term and short-term predictions, providing a versatile tool for investors. By integrating quantitative and qualitative analyses, the bot can offer a more comprehensive view of the market, helping users make informed decisions based on historical data and the immediate impact of news.