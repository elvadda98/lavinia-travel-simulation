<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>B2 Travel Situations Lesson</title>
<style>
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background-color: #f0f4f8;
        color: #333;
        margin: 0;
        padding: 20px;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
    }
    .presentation {
        background: white;
        width: 100%;
        max-width: 800px;
        border-radius: 12px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        overflow: hidden;
        position: relative;
    }
    .slide {
        display: none;
        padding: 40px;
        min-height: 450px;
    }
    .slide.active {
        display: block;
    }
    .slide img {
        width: 100%;
        height: 250px;
        object-fit: cover;
        border-radius: 8px;
        margin-bottom: 20px;
    }
    h1, h2 { color: #2c3e50; margin-top: 0;}
    .controls {
        display: flex;
        justify-content: space-between;
        padding: 20px 40px;
        background: #ecf0f1;
        border-top: 1px solid #bdc3c7;
    }
    button {
        background: #3498db;
        color: white;
        border: none;
        padding: 10px 20px;
        border-radius: 6px;
        cursor: pointer;
        font-size: 16px;
        transition: background 0.3s;
    }
    button:hover { background: #2980b9; }
    button:disabled { background: #95a5a6; cursor: not-allowed; }
    
    /* Vocabulary & Exercises Styles */
    .vocab-item {
        display: flex;
        align-items: center;
        margin-bottom: 15px;
        padding: 10px;
        background: #f8f9fa;
        border-radius: 6px;
    }
    .vocab-item button {
        margin-right: 15px;
        border-radius: 50%;
        width: 40px;
        height: 40px;
        padding: 0;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    .word-bank {
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
        margin-bottom: 20px;
        padding: 15px;
        background: #e8f4fd;
        border-radius: 6px;
        font-weight: bold;
        color: #2980b9;
    }
    .exercise-sentence { margin-bottom: 15px; font-size: 1.1em; }
    input[type="text"] {
        padding: 5px 10px;
        font-size: 1em;
        border: 1px solid #ccc;
        border-radius: 4px;
        width: 150px;
    }
    
    /* Validation Colors */
    .correct { background-color: #d4edda; border-color: #28a745; }
    .wrong { background-color: #f8d7da; border-color: #dc3545; }
    .typo { background-color: #fff3cd; border-color: #ffc107; }
    .typo-note { font-size: 0.85em; color: #856404; margin-left: 10px; font-style: italic; }
    
    .mic-btn { background: #e74c3c; margin-top: 10px;}
    .mic-btn:hover { background: #c0392b; }
</style>
</head>
<body>

<div class="presentation">
    <div class="slide active">
        <h2>1. The Specific Recommendation</h2>
        <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=800&q=80" alt="Restaurant">
        <p><strong>Scenario:</strong> You are asking a hotel receptionist for a place to eat, but you have specific needs.</p>
        <p><strong>Challenge:</strong> Explain <em>why</em> you want a certain type of place (e.g., quiet, local vibe) rather than just asking "Where is a good restaurant?"</p>
        <p><strong>Useful Phrase:</strong> "I was wondering if you could recommend a place..."</p>
    </div>

    <div class="slide">
        <h2>2. The Shopping Exchange</h2>
        <img src="https://images.unsplash.com/photo-1441984904996-e0b6ba687e04?auto=format&fit=crop&w=800&q=80" alt="Clothing Store">
        <p><strong>Scenario:</strong> You bought a souvenir or clothing item, but noticed a small defect or need a different size.</p>
        <p><strong>Challenge:</strong> Explain the issue clearly and ask for an exchange or a small discount.</p>
        <p><strong>Useful Phrase:</strong> "Would it be possible to exchange this for..."</p>
    </div>

    <div class="slide">
        <h2>3. The Transport Inquiry</h2>
        <img src="https://images.unsplash.com/photo-1515162816999-a0c47dc192f7?auto=format&fit=crop&w=800&q=80" alt="Train Station">
        <p><strong>Scenario:</strong> You are at an information desk trying to decide between the train, a bus, or a rideshare.</p>
        <p><strong>Challenge:</strong> Compare options based on time, cost, and convenience.</p>
        <p><strong>Useful Phrase:</strong> "Which would you recommend if I'm in a rush?"</p>
    </div>

    <div class="slide">
        <h2>4. The "Minor Adjustment" at a Cafe</h2>
        <img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?auto=format&fit=crop&w=800&q=80" alt="Cafe">
        <p><strong>Scenario:</strong> You are at a cafe and your order isn't quite right (e.g., wrong milk, cold coffee).</p>
        <p><strong>Challenge:</strong> Politely point out the mistake and ask for a replacement without being aggressive.</p>
        <p><strong>Useful Phrase:</strong> "Excuse me, I think there might be a mistake..."</p>
    </div>

    <div class="slide">
        <h2>5. The "Chatty" Uber Driver</h2>
        <img src="https://images.unsplash.com/photo-1449965408869-eaa3f722e40d?auto=format&fit=crop&w=800&q=80" alt="Taxi">
        <p><strong>Scenario:</strong> You are sitting next to a driver or passenger who starts a friendly conversation.</p>
        <p><strong>Challenge:</strong> Share anecdotes about your travels and compare the city to your hometown.</p>
        <p><strong>Useful Phrase:</strong> "I've found that the culture here is quite different from..."</p>
    </div>

    <div class="slide">
        <h2>Study List: Useful Vocabulary</h2>
        <p>Click the speaker icon to listen to the native pronunciation.</p>
        <div id="vocab-container"></div>
    </div>

    <div class="slide">
        <h2>Writing Practice: Fill in the Gaps</h2>
        <p>Complete the sentences using the words from the bank below.</p>
        <div class="word-bank" id="writing-word-bank"></div>
        <div id="writing-exercises"></div>
        <button onclick="checkWriting()" style="margin-top: 15px;">Check Answers</button>
    </div>

    <div class="slide">
        <h2>Pronunciation Practice</h2>
        <p>Read the scenario and speak the missing word. <em>(Requires microphone permission)</em></p>
        <div class="word-bank" id="pronunciation-word-bank"></div>
        <div id="pronunciation-exercises"></div>
    </div>

    <div class="controls">
        <button id="prevBtn" onclick="changeSlide(-1)" disabled>Previous</button>
        <span id="slideCounter" style="align-self: center; font-weight: bold;">1 / 8</span>
        <button id="nextBtn" onclick="changeSlide(1)">Next</button>
    </div>
</div>

<script>
    // Navigation Logic
    let currentSlide = 0;
    const slides = document.querySelectorAll('.slide');
    
    function changeSlide(direction) {
        slides[currentSlide].classList.remove('active');
        currentSlide += direction;
        slides[currentSlide].classList.add('active');
        
        document.getElementById('prevBtn').disabled = currentSlide === 0;
        document.getElementById('nextBtn').disabled = currentSlide === slides.length - 1;
        document.getElementById('slideCounter').innerText = `${currentSlide + 1} / ${slides.length}`;
    }

    // Levenshtein Distance for Typo Forgiveness
    function getEditDistance(a, b) {
        if(a.length === 0) return b.length; 
        if(b.length === 0) return a.length; 
        var matrix = [];
        for(var i = 0; i <= b.length; i++){ matrix[i] = [i]; }
        for(var j = 0; j <= a.length; j++){ matrix[0][j] = j; }
        for(var i = 1; i <= b.length; i++){
            for(var j = 1; j <= a.length; j++){
                if(b.charAt(i-1) == a.charAt(j-1)){
                    matrix[i][j] = matrix[i-1][j-1];
                } else {
                    matrix[i][j] = Math.min(matrix[i-1][j-1] + 1, Math.min(matrix[i][j-1] + 1, matrix[i-1][j] + 1));
                }
            }
        }
        return matrix[b.length][a.length];
    }

    function checkAnswerTypoTolerance(input, target) {
        let cleanInput = input.trim().toLowerCase();
        let cleanTarget = target.trim().toLowerCase();
        if (cleanInput === cleanTarget) return { status: 'correct' };
        
        let distance = getEditDistance(cleanInput, cleanTarget);
        let allowedTypos = cleanTarget.length > 5 ? 2 : 1;
        
        if (distance <= allowedTypos) {
            return { status: 'typo', note: `(Correct spelling: ${target})` };
        }
        return { status: 'wrong' };
    }

    // Data
    const vocabData = ["wondering", "possible", "recommend", "mistake", "found", "interested"];
    const exerciseData = [
        { text: "I was [___] if you could recommend a quiet place.", answer: "wondering" },
        { text: "Would it be [___] to exchange this for a medium?", answer: "possible" },
        { text: "Which option would you [___] if I'm in a rush?", answer: "recommend" },
        { text: "Excuse me, I think there might be a [___] with my order.", answer: "mistake" },
        { text: "I've [___] that public transport here is very efficient.", answer: "found" },
        { text: "I'm particularly [___] in local architecture.", answer: "interested" }
    ];

    const pronData = [
        { scenario: "You want to exchange a shirt for a different size. 'Would it be ______?'", answer: "possible" },
        { scenario: "Your coffee is cold. Tell the waiter: 'I think there might be a ______.'", answer: "mistake" },
        { scenario: "Ask the ticket agent for advice on the fastest route: 'Which would you ______?'", answer: "recommend" }
    ];

    // Shuffle Array Function
    function shuffle(array) {
        let currentIndex = array.length, randomIndex;
        while (currentIndex != 0) {
            randomIndex = Math.floor(Math.random() * currentIndex);
            currentIndex--;
            [array[currentIndex], array[randomIndex]] = [array[randomIndex], array[currentIndex]];
        }
        return array;
    }

    // Text to Speech Function
    function speakWord(word) {
        if ('speechSynthesis' in window) {
            let utterance = new SpeechSynthesisUtterance(word);
            utterance.lang = 'en-US'; 
            window.speechSynthesis.speak(utterance);
        } else {
            alert("Sorry, your browser doesn't support text to speech.");
        }
    }

    // Initialize Content
    function init() {
        // Build Vocab
        const vocabContainer = document.getElementById('vocab-container');
        vocabData.forEach(word => {
            vocabContainer.innerHTML += `
                <div class="vocab-item">
                    <button onclick="speakWord('${word}')">🔊</button>
                    <span style="font-size: 1.2em;">${word}</span>
                </div>`;
        });

        // Build Writing Exercises
        const writeBank = document.getElementById('writing-word-bank');
        let shuffledWriteVocab = shuffle([...vocabData]);
        writeBank.innerHTML = "<strong>Word Bank:</strong> " + shuffledWriteVocab.join(" • ");

        const writeEx = document.getElementById('writing-exercises');
        exerciseData.forEach((item, index) => {
            let parts = item.text.split('[___]');
            writeEx.innerHTML += `
                <div class="exercise-sentence">
                    ${index + 1}. ${parts[0]} 
                    <input type="text" id="gap-${index}" data-answer="${item.answer}">
                    ${parts[1]} <span id="note-${index}" class="typo-note"></span>
                </div>`;
        });

        // Build Pronunciation Exercises
        const pronBank = document.getElementById('pronunciation-word-bank');
        let shuffledPronVocab = shuffle(["possible", "mistake", "recommend"]);
        pronBank.innerHTML = "<strong>Word Bank:</strong> " + shuffledPronVocab.join(" • ");

        const pronEx = document.getElementById('pronunciation-exercises');
        pronData.forEach((item, index) => {
            pronEx.innerHTML += `
                <div class="exercise-sentence" style="margin-top: 25px;">
                    <strong>Scenario ${index + 1}:</strong> ${item.scenario}<br>
                    <button class="mic-btn" onclick="startDictation(${index}, '${item.answer}')">🎤 Click & Speak Answer</button>
                    <span id="pron-result-${index}" style="margin-left: 10px; font-weight: bold;"></span>
                    <span id="pron-note-${index}" class="typo-note"></span>
                </div>`;
        });
    }

    // Check Writing Exercises
    function checkWriting() {
        exerciseData.forEach((item, index) => {
            let inputEl = document.getElementById(`gap-${index}`);
            let noteEl = document.getElementById(`note-${index}`);
            let result = checkAnswerTypoTolerance(inputEl.value, item.answer);
            
            inputEl.className = '';
            noteEl.innerText = '';
            
            if (result.status === 'correct') {
                inputEl.classList.add('correct');
            } else if (result.status === 'typo') {
                inputEl.classList.add('typo');
                noteEl.innerText = result.note;
            } else {
                inputEl.classList.add('wrong');
            }
        });
    }

    // Web Speech API for Pronunciation
    function startDictation(index, targetAnswer) {
        if (window.hasOwnProperty('webkitSpeechRecognition')) {
            var recognition = new webkitSpeechRecognition();
            recognition.continuous = false;
            recognition.interimResults = false;
            recognition.lang = "en-US";
            recognition.start();

            let resultSpan = document.getElementById(`pron-result-${index}`);
            let noteSpan = document.getElementById(`pron-note-${index}`);
            resultSpan.innerText = "Listening...";
            resultSpan.style.color = "#333";
            noteSpan.innerText = "";

            recognition.onresult = function(e) {
                let transcript = e.results[0][0].transcript;
                recognition.stop();
                
                // Extract just the word if they spoke a whole sentence by accident
                let words = transcript.toLowerCase().split(' ');
                let matchResult = { status: 'wrong' };
                let heardWord = transcript;

                // Check each word they said against the target to see if the target was included
                for(let w of words) {
                    let res = checkAnswerTypoTolerance(w, targetAnswer);
                    if(res.status === 'correct' || res.status === 'typo') {
                        matchResult = res;
                        heardWord = w;
                        break;
                    }
                }

                if (matchResult.status === 'correct') {
                    resultSpan.innerText = `✔️ Heard: "${heardWord}"`;
                    resultSpan.style.color = "green";
                } else if (matchResult.status === 'typo') {
                    resultSpan.innerText = `🟡 Heard: "${heardWord}"`;
                    resultSpan.style.color = "#d4ac0d"; // dark yellow
                    noteSpan.innerText = matchResult.note;
                } else {
                    resultSpan.innerText = `❌ Heard: "${transcript}" (Try again)`;
                    resultSpan.style.color = "red";
                }
            };

            recognition.onerror = function(e) {
                recognition.stop();
                resultSpan.innerText = "Microphone error or no speech detected.";
            }
        } else {
            alert("Speech recognition is not supported in this browser. Try Google Chrome.");
        }
    }

    window.onload = init;
</script>

</body>
</html>
