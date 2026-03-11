# Phase 10: Multimodal AI

Work with images, audio, video, and more.

## What You'll Learn

- [ ] Multimodal AI Concepts
- [ ] Image Understanding
- [ ] Image Generation
- [ ] Video Understanding
- [ ] Audio Processing
- [ ] Text-to-Speech & Speech-to-Text
- [ ] Building Multimodal Applications

## Topics

### What is Multimodal AI?

AI systems that can process and generate multiple types of data:
- **Text** ↔ **Images**
- **Text** ↔ **Audio**
- **Text** ↔ **Video**
- Any combination

### Use Cases

- Visual question answering
- Image captioning
- Document analysis (OCR + understanding)
- Video summarization
- Voice assistants
- Content generation

### Image Understanding

#### OpenAI Vision API

```python
from openai import OpenAI
import base64

client = OpenAI()

# From URL
response = client.chat.completions.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "What's in this image?"},
                {"type": "image_url", "image_url": {"url": "https://example.com/image.jpg"}}
            ]
        }
    ],
    max_tokens=300
)

print(response.choices[0].message.content)

# From base64
def encode_image(image_path):
    with open(image_path, "rb") as f:
        return base64.standard_b64encode(f.read()).decode("utf-8")

base64_image = encode_image("local_image.jpg")

response = client.chat.completions.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe this image"},
                {"type": "image_url", "image_url": {
                    "url": f"data:image/jpeg;base64,{base64_image}"
                }}
            ]
        }
    ]
)
```

#### Claude Vision

```python
import anthropic
import base64

client = anthropic.Anthropic()

with open("image.jpg", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-3-opus-20240229",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/jpeg",
                        "data": image_data
                    }
                },
                {
                    "type": "text",
                    "text": "What do you see in this image?"
                }
            ]
        }
    ]
)
```

### Image Generation

#### DALL-E API

```python
from openai import OpenAI

client = OpenAI()

response = client.images.generate(
    model="dall-e-3",
    prompt="A futuristic city with flying cars, digital art style",
    size="1024x1024",
    quality="standard",
    n=1
)

image_url = response.data[0].url
print(image_url)

# Image editing
response = client.images.edit(
    image=open("original.png", "rb"),
    mask=open("mask.png", "rb"),
    prompt="Add a sunset in the background",
    size="1024x1024"
)
```

### Audio Processing

#### Speech-to-Text (Whisper)

```python
from openai import OpenAI

client = OpenAI()

# Transcribe audio
with open("audio.mp3", "rb") as audio_file:
    transcript = client.audio.transcriptions.create(
        model="whisper-1",
        file=audio_file
    )

print(transcript.text)

# With timestamps
transcript = client.audio.transcriptions.create(
    model="whisper-1",
    file=audio_file,
    response_format="verbose_json",
    timestamp_granularities=["word"]
)
```

#### Text-to-Speech

```python
from openai import OpenAI

client = OpenAI()

response = client.audio.speech.create(
    model="tts-1",
    voice="alloy",  # alloy, echo, fable, onyx, nova, shimmer
    input="Hello! Welcome to the AI Engineering roadmap."
)

# Save to file
response.stream_to_file("output.mp3")
```

### Video Understanding

```python
import cv2
import base64
from openai import OpenAI

client = OpenAI()

def extract_frames(video_path, num_frames=5):
    video = cv2.VideoCapture(video_path)
    total_frames = int(video.get(cv2.CAP_PROP_FRAME_COUNT))
    frames = []

    for i in range(num_frames):
        frame_num = int(total_frames * i / num_frames)
        video.set(cv2.CAP_PROP_POS_FRAMES, frame_num)
        ret, frame = video.read()
        if ret:
            _, buffer = cv2.imencode('.jpg', frame)
            frames.append(base64.b64encode(buffer).decode('utf-8'))

    video.release()
    return frames

def analyze_video(video_path):
    frames = extract_frames(video_path)

    content = [{"type": "text", "text": "Describe what happens in this video:"}]
    for frame in frames:
        content.append({
            "type": "image_url",
            "image_url": {"url": f"data:image/jpeg;base64,{frame}"}
        })

    response = client.chat.completions.create(
        model="gpt-4-vision-preview",
        messages=[{"role": "user", "content": content}],
        max_tokens=500
    )

    return response.choices[0].message.content
```

### Hugging Face Multimodal

```python
from transformers import pipeline

# Image captioning
captioner = pipeline("image-to-text", model="Salesforce/blip-image-captioning-base")
result = captioner("image.jpg")
print(result[0]['generated_text'])

# Visual QA
vqa = pipeline("visual-question-answering")
result = vqa(image="image.jpg", question="What color is the car?")
print(result)

# Audio classification
classifier = pipeline("audio-classification")
result = classifier("audio.wav")
print(result)
```

## Exercises

1. **Image Analyzer**: Build an app that describes uploaded images
2. **Voice Assistant**: Create a voice-in, voice-out chatbot
3. **Video Summary**: Build a tool that summarizes YouTube videos

## Code Example: Multimodal Assistant

```python
from openai import OpenAI
import base64

client = OpenAI()

class MultimodalAssistant:
    def __init__(self):
        self.history = []

    def chat_text(self, message: str) -> str:
        self.history.append({"role": "user", "content": message})
        response = client.chat.completions.create(
            model="gpt-4",
            messages=self.history
        )
        reply = response.choices[0].message.content
        self.history.append({"role": "assistant", "content": reply})
        return reply

    def analyze_image(self, image_path: str, question: str) -> str:
        with open(image_path, "rb") as f:
            image_data = base64.b64encode(f.read()).decode()

        response = client.chat.completions.create(
            model="gpt-4-vision-preview",
            messages=[{
                "role": "user",
                "content": [
                    {"type": "text", "text": question},
                    {"type": "image_url", "image_url": {
                        "url": f"data:image/jpeg;base64,{image_data}"
                    }}
                ]
            }]
        )
        return response.choices[0].message.content

    def transcribe_audio(self, audio_path: str) -> str:
        with open(audio_path, "rb") as f:
            transcript = client.audio.transcriptions.create(
                model="whisper-1",
                file=f
            )
        return transcript.text

    def speak(self, text: str, output_path: str = "output.mp3"):
        response = client.audio.speech.create(
            model="tts-1",
            voice="nova",
            input=text
        )
        response.stream_to_file(output_path)
        return output_path
```

## Resources

- [OpenAI Vision](https://platform.openai.com/docs/guides/vision)
- [OpenAI Audio](https://platform.openai.com/docs/guides/speech-to-text)
- [Hugging Face Multimodal](https://huggingface.co/tasks)
- [Claude Vision](https://docs.anthropic.com/claude/docs/vision)

## Next Phase

Continue to [Phase 11: Model Context Protocol](../11-model-context-protocol/).
