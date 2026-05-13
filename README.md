EDITH (SERVANT) AI Assistant - Workflow & Documentation

Overview
EDITH (also referred to as SERVANT AI) is an advanced, multi-modal desktop AI assistant integrated with voice control, facial recognition security, an active surveillance mode, a dynamic 3D holographic UI, browser automation, and a SQLite-based long-term memory system. It integrates with a backend neural core (Maya) for intelligent, open-ended conversational processing and features an automated Telegram-based intrusion alert system.

Core Modules & Features

1. Voice Interface & Commands
- Speech Recognition: Utilizes Python's `speech_recognition` via `pyaudio` to listen for a wake-word ("servant" or "hey servant").
- Text-to-Speech: Uses native SAPI5 with dynamic emotional modulation (adjusting speed and volume for states like "happy", "warning", "intelligent").
- PC Control Logic: Automates local system actions like opening apps (Notepad, Calculator), controlling media (play/pause, volume up/down, mute), closing windows, and reporting the current time.

2. Maya Neural Core Integration
- For queries that don't match built-in logic, EDITH acts as a frontend router, forwarding requests to the Maya local server (`http://localhost:3001/chat`).
- Handles complex AI responses, parses emotion tags (e.g. `[EMOTION: HAPPY]`), and fetches 3D holographic coordinates recursively from Maya's LLM engine.

3. Face Recognition & Security (Phase 3, 4, 8)
- Face Loading: Loads known user photos from the `known_faces` directory and generates face encodings using `face_recognition`.
- Authentication: Restricts sensitive capabilities unless a known face is detected or a Voice Passcode ("alpha protocol" or "admin") is provided.
- Intrusion Alerts: If an unknown face is detected, it triggers a visual and audible alarm, captures a frame, saves it to `intruders/`, and fires an asynchronous Telegram alert via `telegram_notifier.py` with the photo attachment.

 4. Surveillance Mode (Phase 5)
- Toggled by voice ("surveillance mode") or GUI.
- Uses OpenCV frame-by-frame background subtraction (`cv2.absdiff` and `cv2.findContours`) to detect significant motion in the camera's view.
- Like face detection, motion events trigger a 15-second cooldown alert, capturing the frame and sending it to Telegram.

5. Browser Automation & Internet Fetching (Phase 6, 9)
- Selenium Chrome: Opens websites (YouTube, Google) directly and can perform Google queries on command.
- Wikipedia: Proactively retrieves three-sentence summaries for questions formatted like "who is..." or "what is...".

6. Holographic Projection System
- Projects simulated 3D holographic wireframes in an interactive CustomTkinter (`ctk.CTkToplevel`) translucent window.
- The user requests a subject ("project Iron Man" or "hologram car"), and EDITH contacts Maya to procedurally generate a JSON containing 3D coordinate vertices (`[x,y,z]`) and edge arrays.
- Renders the wireframe using Python Canvas and math rotation matrices, featuring a cyber HUD aesthetic (scanlines, glowing cyan elements, rotating data rings).

7. SQLite Long-Term Memory (Phase 7)
- Stores user-defined memories in `servant_brain.db`.
- Triggered by "remember that..." and reads back the 3 most recent entries via "read my memories".

System Workflow Loop
1. Initialization: CustomTkinter dark-mode GUI builds. SQLite DB connects. SAPI5 speech probes for female voices. Camera index 0 starts capturing via `cv2.CAP_DSHOW`.
2. Background Threading:
   - GUI loop runs continuously (`root.mainloop()`).
   - Camera loop (`update_camera()`) updates every 30ms, running face recognition on every other frame.
   - Voice loop runs a continuous blocking thread, waiting for a wake event (button, voice wake-word).
   - Once awake, waits for a 5-second voice command.
3. Execution Routing:
   - User speaks -> STT processes command -> Checks local rule set (`execute_pc_command`).
   - If not handled -> Contacts Maya backend.
   - If handled locally, executes the relevant function (e.g., toggling surveillance, executing web search, opening hologram window).
   - System goes back to sleep mode if timeout occurs or by command ("sleep").

Dependencies
customtkinter, speech_recognition, pyttsx3, pyaudio, opencv-python (cv2), face_recognition, Pillow, selenium, wikipedia, requests, pyautogui, sqlite3, python-telegram-bot, pywin32.


                                               
                                                ""!! edith in delevelopment phase now !!""
