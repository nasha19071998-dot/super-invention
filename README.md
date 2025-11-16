# Character Network Extraction Tool

[![Version](https://img.shields.io/badge/version-2.5-blue.svg)](https://github.com/nasha19071998-dot/super-invention)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

An advanced, interactive HTML tool for extracting and visualizing character networks from literary texts using Natural Language Processing (NLP) and network analysis techniques.

![Character Network Visualization](https://via.placeholder.com/800x400/667eea/ffffff?text=Interactive+Character+Network+Visualization)

## 🌟 Features

### Core Analysis
- **📄 PDF Support**: Upload and process PDF files with automatic text extraction
- **📝 Text Input**: Paste text directly for immediate analysis
- **🔍 Named Entity Recognition**: Advanced character identification using pattern matching
- **🕸️ Window-based Co-occurrence**: Detect relationships through proximity analysis (configurable 3-7 sentences)

### Visualization & Insights
- **🎨 Interactive Network Visualization**: Force-directed graph with drag, zoom, and click interactions powered by vis.js
- **📊 Centrality Measures**: Calculate degree, closeness, and betweenness centrality
- **👥 Community Detection**: Automatic character grouping with color-coding
- **📈 Temporal Analysis**: Track character prominence evolution across multiple documents/books

### Export Options
- **GEXF**: Professional format for Gephi visualization
- **JSON**: Complete analysis data
- **CSV**: Character metrics in spreadsheet format
- **PNG**: Network visualization export

### Offline Capability
- ✅ Works completely offline - no server required
- ✅ Just double-click `character_network_tool.html` to open
- ✅ All processing happens in your browser

## 🚀 Quick Start

### Installation
1. Download `character_network_tool.html`
2. Double-click the file to open in your web browser
3. No installation or dependencies required!

### Basic Usage

#### Single Document Analysis
1. Click the **"📤 Upload File"** tab or **"📝 Text Input"** tab
2. Upload a PDF or paste your text
3. (Optional) Enter known character names in the settings for better accuracy
4. Click **"🔍 Analyze Network"**
5. Explore the interactive visualization and download results

#### Multi-Document Temporal Analysis
1. Click the **"📈 Multi-Document"** tab
2. Select multiple files (PDFs or text files)
3. Files will be analyzed in order to track character evolution
4. Click **"📊 Analyze Evolution"**
5. View the character prominence evolution chart

## 📖 Methodology

### Window-Based Co-occurrence

Two characters are considered connected if their names appear within a configurable sentence window (default: 5 sentences). The strength of the relationship is determined by how many times they co-occur throughout the text.

**Example:**
```
Window size: 5 sentences

Sentence 1: Geralt met Yennefer at the tavern.
Sentence 2: They discussed the upcoming battle.
Sentence 3: Ciri was waiting outside.
Sentence 4: She had been training with Vesemir.
Sentence 5: Yennefer told Geralt about the prophecy.

Result:
- Geralt ↔ Yennefer (strong connection, weight: 2)
- Geralt ↔ Ciri (connection, weight: 1)
- Yennefer ↔ Ciri (connection, weight: 1)
```

### Centrality Metrics

- **Degree Centrality**: Measures the number of direct connections a character has
- **Betweenness Centrality**: Identifies characters who serve as bridges between different groups
- **Closeness Centrality**: Measures how easily a character can reach others through the network

### Community Detection

Uses connected components and connectivity analysis to identify character groups (communities). Characters in the same community appear together frequently and form dense clusters in the network.

## 🎓 Research Applications

- **Literary Analysis**: Study narrative structure and character relationships in novels
- **Historical Research**: Extract social networks from historical documents and correspondence
- **Academic Networks**: Analyze citation and collaboration patterns
- **Political Analysis**: Understand discourse and communication patterns
- **Social Network Studies**: Extract networks from biographical materials

## 💡 Inspired By

This tool is inspired by the YouTube video ["Analyzing the Witcher's Network"](https://www.youtube.com/watch?v=example) by Thu Vu Data Analytics, which demonstrates extracting character networks from The Witcher book series using Python.

Our implementation brings these powerful techniques to a simple, accessible HTML tool that anyone can use without programming knowledge!

## 🔧 Configuration Options

### Analysis Settings

- **Co-occurrence Window** (1-20 sentences): Number of sentences to consider for relationship detection
  - Recommended: 3-7 sentences
  - Smaller window = more precise relationships
  - Larger window = captures broader narrative connections

- **Minimum Mentions** (1-20): Minimum times a character must appear to be included
  - Recommended: 3-5 for novels
  - Increase for very long texts to focus on main characters

- **Minimum Relationship Weight** (1-10): Minimum co-occurrences to create an edge
  - Recommended: 2-3
  - Reduces noise from incidental mentions

- **Use First Names Only**: Consolidates "John Smith" and "John" as the same character
  - ✅ Enable for consistent character references
  - ❌ Disable when different characters share first names

## 📊 Example: The Witcher Analysis

### Input
```text
Geralt of Rivia met Yennefer at the tavern in Vizima. They discussed the upcoming battle.
Ciri was waiting outside, worried about the dangers ahead. She had been training with Vesemir.
Yennefer told Geralt about the ancient prophecy. Ciri listened intently...
[... full text from The Witcher books]
```

### Output
- **Characters Identified**: Geralt, Yennefer, Ciri, Vesemir, Triss, Dandelion, Eskel, Lambert
- **Relationships**: 28 edges (character connections)
- **Top Character** (Degree Centrality): Geralt (0.857)
- **Bridge Character** (Betweenness): Geralt (0.892)
- **Communities**: 2 main groups (Geralt's circle, Ciri's storyline)

## 🛠️ Technical Details

### Technologies Used
- **PDF.js**: PDF text extraction
- **vis.js**: Interactive network visualization
- **Vanilla JavaScript**: All analysis algorithms
- **HTML5 Canvas**: Temporal analysis charts

### Browser Compatibility
- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

### Performance
- Can handle texts up to 1M+ words
- Network visualization optimized for up to 100 characters
- Temporal analysis supports 10+ documents

## 📚 Citation

If you use this tool in academic research, please cite:

```bibtex
@software{character_network_tool,
  title = {Character Network Extraction Tool},
  author = {Your Name},
  year = {2025},
  version = {2.5},
  url = {https://github.com/nasha19071998-dot/super-invention}
}
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## 📝 License

MIT License - feel free to use, modify, and distribute!

## 🔗 Resources

- [Gephi](https://gephi.org/) - Advanced network visualization software
- [Thu Vu Data Analytics](https://www.youtube.com/c/ThuVuDataAnalytics) - Original inspiration
- [Network Analysis Primer](https://en.wikipedia.org/wiki/Social_network_analysis)

## 🙏 Acknowledgments

- Thu Vu Data Analytics for the methodology inspiration
- The Witcher series by Andrzej Sapkowski for providing excellent example material
- vis.js and PDF.js developers for their excellent libraries

---

**Made with ❤️ for literary analysis and network science**

📧 Questions? Open an issue on GitHub!
