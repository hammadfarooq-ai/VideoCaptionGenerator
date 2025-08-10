# Video Caption Generator

## Overview

This Python script automates the process of generating captions for a video file using speech recognition and adding them to the video with multiple font styles. It is designed to run in a Google Colab environment, leveraging libraries like `moviepy`, `Pillow`, `pydub`, and `SpeechRecognition` to process video, extract audio, perform speech-to-text conversion, and overlay captions with at least 18 different font styles.

## Features

- **Video Input**: Accepts a video file (e.g., `.mp4`, `.avi`) uploaded via Google Colab.
- **Audio Extraction**: Extracts audio from the video using `moviepy`.
- **Speech Recognition**: Converts audio to text using Google's Speech Recognition API, splitting audio based on silence for accurate caption timing.
- **Font Styling**: Applies captions using at least 18 user-uploaded TrueType (`.ttf`) fonts, with each font used in equal-duration segments of the video.
- **Error Handling**: Includes robust error handling for file uploads, font validation, speech recognition, and video processing.
- **Colab Compatibility**: Avoids ImageMagick dependencies by using Pillow for text rendering and includes setup commands for dependencies.
- **Output**: Saves the final video with captions as `output_video_with_captions.mp4` and automatically downloads it in Colab.

## Prerequisites

- **Google Colab Environment**: The script is designed for Google Colab, which provides a cloud-based Python environment.
- **Internet Connection**: Required for Google's Speech Recognition API.
- **TrueType Fonts**: At least 18 `.ttf` font files (e.g., from Google Fonts or other sources).
- **Video File**: A video file with audio (e.g., `.mp4`, `.avi`) for processing.

## Setup Instructions

1. **Open Google Colab**:

   - Create a new notebook in Google Colab.

2. **Install Dependencies**:

   - Run the following commands in a Colab cell to install required packages:

     ```bash
     # Install required packages
     !pip install moviepy==2.0.0.dev2 Pillow==10.4.0 SpeechRecognition==3.10.4 pydub==0.25.1
     
     # Install ffmpeg for audio processing
     !apt update -qq
     !apt install -y -qq ffmpeg
     ```

3. **Prepare Fonts**:

   - Collect at least 18 `.ttf` font files. You can download free fonts from sites like Google Fonts or DaFont.
   - Ensure fonts are compatible with Pillow (TrueType format).

4. **Prepare Video**:

   - Ensure your video file has clear audio for speech recognition. Short videos (under 5 minutes) are recommended due to Colab’s resource limits.

## Usage

1. **Copy the Script**:

   - Paste the provided Python script into a Colab cell. The script is available in the project code.

2. **Run the Script**:

   - Execute the cell. The script will:
     - Prompt you to upload a video file.
     - Prompt you to upload at least 18 `.ttf` font files.
     - Process the video, extract audio, generate captions, and apply them with different fonts.
     - Save and download the output video (`output_video_with_captions.mp4`).

3. **Handle Prompts**:

   - When prompted, upload one video file via the Colab file picker.
   - Upload at least 18 `.ttf` font files when prompted.
   - Monitor the output for warnings (e.g., invalid fonts or speech recognition issues).

4. **Output**:

   - The final video with captions is saved as `output_video_with_captions.mp4` and automatically downloaded.
   - Temporary files (audio, fonts, input video) are cleaned up to free space.

## Script Details

- **Libraries Used**:

  - `moviepy`: For video processing and caption overlay.
  - `Pillow`: For text rendering (avoids ImageMagick dependencies).
  - `pydub`: For audio extraction and silence-based chunking.
  - `SpeechRecognition`: For speech-to-text conversion using Google's API.
  - `google.colab.files`: For file uploads and downloads in Colab.

- **Key Steps**:

  1. Upload and validate video and font files.
  2. Extract audio from the video.
  3. Split audio into chunks based on silence for accurate caption timing.
  4. Perform speech recognition on each chunk to generate timed captions.
  5. Apply captions to the video using different fonts for each segment.
  6. Composite and save the final video.

- **Error Handling**:

  - Validates font files using `PIL.ImageFont.truetype`.
  - Handles speech recognition failures gracefully (empty text for unrecognizable audio).
  - Checks for valid video and audio inputs.
  - Warns if no subtitles are generated (e.g., due to silent audio).

- **Font Usage**:

  - The video duration is divided equally among the 18 fonts.
  - Each caption uses the font corresponding to its time segment.
  - Captions are white with a black background, centered at the bottom, with a fontsize of 50.

## Troubleshooting

- **No Subtitles Generated**:

  - **Cause**: The audio may be silent, too noisy, or not recognizable by the speech recognition API.
  - **Solution**: Ensure the video has clear audio. Test with a sample video with spoken content. Adjust `min_silence_len` (e.g., to 500) or `silence_thresh` (e.g., to `sound.dBFS-14`) in the `split_on_silence` call for better chunking.

- **Font Errors**:

  - **Cause**: Uploaded `.ttf` files may be corrupted or incompatible with Pillow.
  - **Solution**: Verify fonts are TrueType and test them locally with a tool like Font Book (Mac) or Font Viewer (Windows). Download fonts from reliable sources.

- **Colab Resource Limits**:

  - **Cause**: Large videos or long processing times may exceed Colab’s memory or storage limits.
  - **Solution**: Use shorter videos (under 5 minutes) or reduce resolution before uploading.

- **Speech Recognition API Errors**:

  - **Cause**: Google’s API requires an internet connection and may fail with rate limits or network issues.
  - **Solution**: Ensure a stable internet connection. Alternatively, modify the script to use `recognize_sphinx` for offline speech recognition (requires installing `pocketsphinx`).

## Limitations

- **Speech Recognition Accuracy**: Depends on audio quality and Google’s API. Noisy or unclear audio may result in inaccurate or missing captions.
- **Colab Constraints**: Limited to Colab’s runtime environment (e.g., memory, storage, and execution time limits).
- **Font Rendering**: Fixed fontsize and styling. Modify `TextClip` parameters (e.g., `fontsize`, `color`, `position`) for customization.
- **Language Support**: Google’s API primarily supports English. For other languages, specify the language code in `recognizer.recognize_google(audio_data, language="en-US")`.

## Future Improvements

- Add support for offline speech recognition (e.g., using `pocketsphinx`).
- Allow customization of caption appearance (e.g., font size, color, position) via user input.
- Optimize for longer videos by processing audio in smaller batches.
- Add support for subtitle alignment or multiple languages.

## License

This project is provided as-is for personal use. Ensure compliance with the licenses of used libraries (`moviepy`, `Pillow`, `pydub`, `SpeechRecognition`) and uploaded fonts.

## Contact

For issues or feature requests, please contact the project maintainer or raise an issue in the repository (if applicable).