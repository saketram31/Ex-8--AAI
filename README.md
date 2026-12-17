 <H3>ENTER YOUR NAME :SAKETRAM R</H3>
<H3>ENTER YOUR REGISTER NO. : 212223230181</H3>
<H3>EX. NO.10</H3>
<H1 ALIGN =CENTER>Implementation of Speech Recognition</H1>
<H3>Aim:</H3> 
 To implement the conversion of live speech to text.<BR>
<h3>Algorithm:</h3>
Step 1: Import the speech_recognition library<Br>
Step 2: Initialize the Recognizer<Br>
Step 3: Create an instance of the Recognizer class, which will be used for recognizing speech.<Br>
Step 4: Set the duration for audio capture<Br>
Step 5: Define a variable to specify the duration (in seconds) for which the program will capture audio from the microphone.<Br>
Step 6: Display a message in the console to prompt the user to speak.<Br>
Step 7: Capture audio from the default microphone<Br>
Step 9: Use the default microphone as the audio source.<Br>
Step 10: Record audio for the specified duration using the Recognizer instance.<Br>
Step 11: Perform speech recognition with exceptional handling:<Br>
•	Attempt to recognize speech from the captured audio using the Google Speech Recognition service.<Br>
•	If successful, print the recognized text.<Br>
•	Handle specific exceptions: If the recognition result is unknown or if there is an issue with the request to the Google Speech Recognition service, print corresponding error messages.<Br>
•	A generic exception block captures any other unexpected errors.<Br>

<H3>Program:</H3>

```python

import speech_recognition as sr


def record_audio():
    r = sr.Recognizer()
    r.energy_threshold = 6000
    voicedata = ''
    try:
        with sr.Microphone() as source:
            print("Listening...")
            audio = r.listen(source)
            voicedata = r.recognize_google(audio, language='en-US')
    except sr.UnknownValueError:
        print("Unable to Recognize Audio")
    except sr.RequestError:
        print("Unable to find the Resource")
    return voicedata


close = ['stop', 'close', 'exit']

while True:
    text = record_audio()
    if text:
        print(text)
    if text.lower() in close:
        break

```

<H3> Output:</H3>

<img width="666" height="138" alt="image" src="https://github.com/user-attachments/assets/2f280187-706f-45ea-b06a-c08dcf6e5c28" />


<H3> Result:</H3>

Thus, we have implemented the Python program that will transcribe the audio file in the file variable and print the transcribed text.
