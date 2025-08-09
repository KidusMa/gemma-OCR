# Gemma-3 OCR 🔎

A powerful Optical Character Recognition (OCR) application that leverages Google's Gemma-3 Vision model to extract and structure text from images. Built with Streamlit for an intuitive web interface.

## Features

- **Advanced OCR**: Uses Gemma-3 12B vision model for high-accuracy text extraction
- **Structured Output**: Automatically formats extracted text in clean, organized Markdown
- **User-Friendly Interface**: Simple drag-and-drop file upload with real-time preview
- **Multiple Formats**: Supports PNG, JPG, and JPEG image formats
- **Intelligent Formatting**: Preserves document structure including headings, lists, and code blocks
- **One-Click Processing**: Extract text with a single button click
- **Clear Results**: Easy-to-read output with option to clear and start over

## Prerequisites

Before running this application, ensure you have:

1. **Python 3.7+** installed on your system
2. **Ollama** installed and running locally
3. **Gemma-3 12B model** pulled in Ollama

### Installing Ollama and Gemma-3

1. Install Ollama from [https://ollama.ai](https://ollama.ai)
2. Pull the Gemma-3 model:
   ```bash
   ollama pull gemma3:12b
   ```

## Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd gemma-OCR
   ```

2. Install required Python packages:
   ```bash
   pip install streamlit ollama pillow
   ```

   Or create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install streamlit ollama pillow
   ```

## Usage

1. Start the application:
   ```bash
   streamlit run app.py
   ```

2. Open your web browser and navigate to `http://localhost:8501`

3. Upload an image using the file uploader in the sidebar

4. Click "Extract Text 🔍" to process the image

5. View the structured text output in the main area

6. Use the "Clear 🗑️" button to reset and process a new image

## How It Works

The application follows a simple workflow:

1. **Image Upload**: Users upload an image through the Streamlit interface
2. **Model Processing**: The image is sent to the locally running Gemma-3 vision model via Ollama
3. **Text Extraction**: The model analyzes the image and extracts all readable text
4. **Structured Formatting**: The extracted content is automatically formatted into clean Markdown
5. **Display Results**: The formatted text is displayed in an easy-to-read format

## Technical Details

- **Frontend**: Streamlit web application
- **AI Model**: Google Gemma-3 12B Vision model
- **Model Interface**: Ollama local API
- **Image Processing**: PIL (Python Imaging Library)
- **Supported Formats**: PNG, JPG, JPEG

## Project Structure

```
gemma-OCR/
├── app.py              # Main Streamlit application
├── asset/              # Application assets
│   └── gemma3.png     # Project logo/icon
└── README.md          # This file
```

## Requirements

- `streamlit` - Web application framework
- `ollama` - Python client for Ollama API
- `pillow` - Python Imaging Library for image processing

## Troubleshooting

### Common Issues

1. **"Model not found" error**:
   - Ensure Ollama is running: `ollama serve`
   - Verify the model is installed: `ollama list`
   - Pull the model if missing: `ollama pull gemma3:12b`

2. **Connection errors**:
   - Check that Ollama is running on the default port (11434)
   - Verify no firewall is blocking the connection

3. **Image upload issues**:
   - Ensure the image is in a supported format (PNG, JPG, JPEG)
   - Check file size limitations

### Performance Notes

- Processing time depends on image complexity and system specifications
- Larger images may take longer to process
- The Gemma-3 12B model requires significant computational resources

## Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Google for the Gemma-3 vision model
- Ollama team for the excellent local AI infrastructure
- Streamlit for the intuitive web framework

---

Made with ❤️ using Gemma-3 Vision Model
