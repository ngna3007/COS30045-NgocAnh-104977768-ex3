# Exercise 3: TV Energy Efficiency Data Story

**Student:** Nguyen Ngoc Anh (ID: 104977768)
**Unit:** COS30045 Data Visualization
**Date:** October 2025

## Data Story

### Target Audience

This data story is designed for Australian homeowners aged 25-55 who are actively shopping for a new television. These consumers are cost-conscious and environmentally aware, but they are not technical experts in energy efficiency or electronics. They want practical guidance that helps them make informed purchasing decisions without requiring deep technical knowledge.

### Audience Needs and Interests

Our target audience cares about three main things when buying a television. First, they want to understand their long-term costs beyond the initial purchase price. Second, they need simple comparisons between different TV technologies and brands that are actually available in Australia. Third, they want actionable recommendations they can use immediately when shopping online or in stores.

These consumers are motivated by both financial savings and environmental responsibility. They understand that electricity costs add up over time, and they want to reduce their household carbon footprint. However, they also want to enjoy modern entertainment and are not willing to sacrifice viewing experience for marginal efficiency gains. Our story addresses this balance by showing where efficiency really matters and where consumer choice offers flexibility.

### Visualization Approach

The story uses a narrative structure that mirrors the consumer decision-making journey. We start with market overview to establish context, then dive into the key decision factors such as technology type, screen size, and brand. Each visualization answers a specific question that consumers actually ask when shopping, and the accompanying text translates technical data into practical advice.

By presenting government energy rating data through clear visualizations and plain language explanations, we help consumers understand that energy efficiency is not complicated. The story shows that efficient televisions exist at every price point and size category, empowering consumers to make choices that benefit both their wallets and the environment.

## About the Data

### Data Source

The data used in this visualization comes from the Australian Government Energy Rating website, which maintains a comprehensive database of all televisions registered for sale in Australia. This database is publicly accessible and regularly updated as new models enter the market. The Energy Rating system is administered by the Department of Climate Change, Energy, the Environment and Water in partnership with state and territory governments.

The dataset includes technical specifications, energy consumption measurements, and star ratings for thousands of television models from dozens of manufacturers. All televisions sold in Australia must be registered with the Energy Rating system and display their energy rating label, making this dataset representative of the entire Australian market.

### Data Processing

The raw dataset was processed using KNIME Analytics Platform to prepare it for visualization. Data processing steps included filtering for Australia-specific models, removing duplicate entries, handling missing values, and standardizing brand names for consistency. Screen sizes were converted from centimeters to inches to match consumer expectations, and size categories were created to group similar models together.

Only currently available television models were included in the final analysis to ensure recommendations remain relevant to actual purchasing decisions. Models marked as discontinued or unavailable were excluded. Power consumption data was aggregated by technology type, brand, and size category to reveal meaningful patterns while protecting individual model details.

### Privacy Considerations

This dataset contains no personal information about consumers or households. All data relates to commercial products and their technical specifications. Television manufacturers voluntarily submit this information as part of the regulatory requirement to sell products in Australia. No privacy concerns exist with this public product information dataset.

### Accuracy and Limitations

The energy consumption figures in this dataset are measured under standardized laboratory conditions as defined by Australian and New Zealand standards. Real-world power consumption may vary based on viewing habits, picture settings, and usage patterns. The star rating system provides relative comparisons between models but does not account for actual household electricity costs, which depend on local electricity rates and viewing hours.

The dataset represents televisions registered with the Energy Rating system, which covers the vast majority of models sold through mainstream retailers. However, some niche brands or gray market imports may not be included. The analysis focuses on broad patterns and trends rather than recommending specific models, as product availability changes rapidly in the consumer electronics market.

Data accuracy depends on manufacturer-supplied specifications and government testing protocols. While the Energy Rating system includes compliance checking, it is possible that some models may perform differently in practice than their ratings suggest.

### Ethical Considerations

This visualization aims to inform consumer choice without endorsing specific brands or models. All brands represented in the data are treated equally, and visualizations present factual comparisons without subjective judgments about brand quality or value. The goal is to help consumers understand energy efficiency patterns rather than direct them toward particular purchasing decisions.

The analysis acknowledges that consumer choice involves multiple factors beyond energy efficiency, including price, features, picture quality, and personal preferences. The story presents energy efficiency as one important consideration rather than the only factor that matters.

Environmental impact data and cost estimates are presented honestly with appropriate caveats about assumptions and limitations. The story does not exaggerate potential savings or environmental benefits, maintaining realistic expectations about the impact of individual consumer choices.

## AI Declaration

This project was completed with assistance from Claude Code, an AI coding assistant developed by Anthropic. AI assistance was used for the following aspects of the project:

### Technical Guidance

Claude Code provided guidance on KNIME workflow design, including recommendations for appropriate nodes to use for data cleaning, transformation, and visualization. The AI explained how different KNIME components work and suggested efficient approaches to common data processing tasks.

### Narrative Development

The AI helped structure the data story narrative and suggested ways to present technical information in accessible language for non-expert audiences. It provided feedback on how to organize visualizations into a logical flow that matches consumer decision-making patterns.

### Web Development

Claude Code assisted in creating the HTML structure and CSS styling for the data story webpage. The AI provided code examples and explained how to create a professional presentation that emphasizes content and readability over complex technical features.

### Writing and Documentation

The AI helped draft sections of this README file and the accompanying website text. It suggested ways to explain data limitations, ethical considerations, and technical concepts in clear, straightforward language.

### Original Work

All analytical decisions about which research questions to investigate and how to interpret the data came from my own thinking. I chose which visualizations to create, what patterns to highlight, and what recommendations to make based on my understanding of the Australian TV market and consumer needs. The KNIME workflow design and configuration were my own work, guided by AI suggestions but implemented through my own technical decisions.

The core learning objectives of understanding data visualization principles, creating effective charts, and telling stories with data were achieved through my own effort and analysis. AI assistance provided technical support and accelerated implementation, but the conceptual understanding and analytical insights are my original contributions.
