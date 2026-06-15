# Notes-maker: Speech-to-Text Transcription

This Jupyter notebook transcribes a lecturer's speech from an audio file into readable text using OpenAI's Whisper model. It is designed to run in **Google Colab** with GPU acceleration.

## Features

- Mounts Google Drive to access audio files
- Uses Whisper (large model) for high-accuracy Russian speech recognition
- Displays transcribed text with basic line wrapping
- Outputs device info (GPU/CPU) and processing time

## Requirements

- Google Colab (GPU runtime recommended)
- Audio file (e.g., MP3) placed in Google Drive
- Libraries: `whisper`, `tensorflow`, `time`

## How to Use

1. Upload your audio file to Google Drive.
2. Update the `pathToAudio` variable with the correct path.
3. Run the cells in order.
4. The transcription will be printed as output.

## Example Output

The notebook outputs transcribed Russian speech, device type (e.g., `cuda:0`), and total processing time.

## Notes

- The model used is `large` (approx. 2.88 GB download).
- Transcription quality is best with clear, monologue-style speech.

## Author

Created for educational/research purposes.
