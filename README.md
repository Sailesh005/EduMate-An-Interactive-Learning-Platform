EduMate - AI-Powered Interactive Learning Platform
===================================================

Overview:
---------
EduMate is an AI-integrated desktop application that transforms static educational materials (PDFs, videos, audios, and text) into dynamic and personalized learning experiences. It enhances user engagement and retention by generating interactive content such as quizzes, summaries, flashcards, and gamified modules like CodeQuest and WordScape.

Key Features:
-------------
- Multi-format Input: Supports PDFs, audio recordings, videos, and plain text.
- AI-powered Content Processing: Leverages advanced LLMs (such as Qwen and GPT) and machine learning models to identify and extract important concepts.
- Output Modules:
  - QuizGenie: Automatically creates quizzes based on the provided content.
  - NotesMaker: Generates short, structured notes highlighting key information.
  - AISummarizer: Produces concise summaries of input content using LLMs.
  - Gamified Learning: Offers interactive learning experiences through CodeBlocks, CodeQuest, WordScape, and other modules.
- Personalized Learning: Tailors learning materials according to individual preferences and knowledge levels.
- On-demand Content Generation: Transforms learning materials into different formats whenever required.
- Scalability and Extensibility: Designed to handle large volumes of content and accommodate multiple learning domains.

Tech Stack:
-----------
- Backend: Python, OpenAI Whisper, MoviePy, Pydub, Edge-TTS
- AI/ML Models: Qwen2.5, GPT, BERT, LLaVA, QLoRA
- Database: PostgreSQL (with JSON support, full-text search, and ACID compliance)
- Frontend: GUI-based desktop application

System Architecture:
--------------------
1. **Input Module** – Accepts PDFs, audio, video, or text.
2. **Processing Engine** – Converts input to structured text.
3. **Content Analyzer** – Uses LLMs to extract and summarize key points.
4. **Module Generator** – Produces quizzes, stories, summaries, and games.
5. **Personalizer** – Customizes output based on user profiles.
6. **UI Layer** – Simple, user-friendly interface for learners and educators.

Installation & Usage:
---------------------
1. Install dependencies listed in `requirements.txt`
2. Set up PostgreSQL and initialize the schema using `init_db.sql`
3. Run the application using:
4. Navigate the GUI to upload educational content and generate outputs.

Contributors:
-------------
- Valan Antony Raj G
- Sailesh K
- Sanjay P
- Roopesh Khanna B
- Pragadeesh L A
- Athithiya A
- Nithishkrishna R S
- Mukarram Ahamed U

References:
-----------
- OpenAI Whisper: Speech Recognition
- Qwen2.5 LLM: Content & Reasoning
- LLaVA: Vision + Language Integration
- MoviePy: Video Processing
- Pydub: Audio Handling
- Edge-TTS: Text-to-Speech
- PostgreSQL: Database Backend

License:
--------
This project is for academic and educational use only.

