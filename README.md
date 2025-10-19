<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Table Setting and Customer Service Quiz</title>
    <style>
        body {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #98FB98 0%, #00FA9A 100%);
            min-height: 100%;
        }
        
        html, body {
            height: 100%;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            min-height: 100%;
            display: flex;
            flex-direction: column;
        }
        
        .card {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            margin-bottom: 20px;
        }
        
        .dashboard {
            background: linear-gradient(135deg, #98FB98 0%, #00FA9A 100%);
            color: white;
            text-align: center;
        }
        
        .profile-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .info-item {
            background: rgba(255,255,255,0.2);
            padding: 15px;
            border-radius: 10px;
            backdrop-filter: blur(10px);
        }
        
        .timer {
            font-size: 2em;
            font-weight: bold;
            color: #ff6b6b;
            text-align: center;
            margin: 20px 0;
            padding: 15px;
            background: #fff3cd;
            border-radius: 10px;
            border: 2px solid #ffeaa7;
        }
        
        .question-card {
            position: relative;
            overflow: hidden;
        }
        
        .question-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 2px solid #e9ecef;
        }
        
        .question-number {
            background: linear-gradient(45deg, #FF6B6B, #4ECDC4, #45B7D1);
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }
        
        .question-text {
            font-size: 1.3em;
            font-weight: 600;
            margin-bottom: 25px;
            color: #2d3436;
            line-height: 1.5;
        }
        
        .choices {
            display: grid;
            gap: 15px;
        }
        
        .choice {
            padding: 18px 25px;
            border: 2px solid #e9ecef;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: #f8f9fa;
            font-size: 1.1em;
        }
        
        .choice:hover {
            border-color: #FFD700;
            background: #fff8dc;
            transform: translateY(-2px);
        }
        
        .choice.selected {
            background: #FFD700;
            color: white;
            border-color: #667eea;
        }
        
        .choice.correct {
            background: #00b894;
            border-color: #00b894;
            color: white;
        }
        
        .choice.incorrect {
            background: #e17055;
            border-color: #e17055;
            color: white;
        }
        
        .btn {
            padding: 15px 30px;
            border: none;
            border-radius: 8px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
            text-align: center;
        }
        
        .btn-primary {
            background: linear-gradient(45deg, #FF6B6B, #4ECDC4);
            color: white;
            border: none;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }
        
        .btn-primary:hover {
            background: linear-gradient(45deg, #4ECDC4, #45B7D1);
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }
        
        .btn-success {
            background: #00b894;
            color: white;
        }
        
        .btn-success:hover {
            background: #00a085;
        }
        
        .btn-danger {
            background: #e17055;
            color: white;
        }
        
        .btn-danger:hover {
            background: #d63031;
        }
        
        .btn-youtube {
            background: #ff0000;
            color: white;
        }
        
        .btn-youtube:hover {
            background: #cc0000;
        }
        
        .results {
            text-align: center;
        }
        
        .score {
            font-size: 3em;
            font-weight: bold;
            margin: 20px 0;
        }
        
        .score.pass {
            color: #00b894;
        }
        
        .score.fail {
            color: #e17055;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #2d3436;
        }
        
        .form-group input {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e9ecef;
            border-radius: 8px;
            font-size: 1em;
            transition: border-color 0.3s ease;
        }
        
        .form-group input:focus {
            outline: none;
            border-color: #FFD700;
        }
        
        .hidden {
            display: none;
        }
        
        .progress-bar {
            width: 100%;
            height: 8px;
            background: #e9ecef;
            border-radius: 4px;
            overflow: hidden;
            margin-bottom: 20px;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #FF6B6B 0%, #4ECDC4 25%, #45B7D1 50%, #96CEB4 75%, #FFEAA7 100%);
            transition: width 0.3s ease;
        }
        
        .bonus-time {
            position: absolute;
            top: 20px;
            right: 20px;
            background: #00b894;
            color: white;
            padding: 10px 15px;
            border-radius: 20px;
            font-weight: bold;
            animation: bounceIn 0.5s ease;
        }
        
        @keyframes bounceIn {
            0% { transform: scale(0); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }
        
        .feedback {
            margin-top: 20px;
            padding: 15px;
            border-radius: 8px;
            font-weight: 600;
        }
        
        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        
        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Student Registration -->
        <div id="registration" class="card">
            <h1 style="text-align: center; color: #8A2BE2; margin-bottom: 30px;">📚 PPG SECOND QUARTER SUMMATIVE TEST 1</h1>
            <form id="studentForm">
                <div class="form-group">
                    <label for="studentName">Student Name:</label>
                    <input type="text" id="studentName" required>
                </div>
                <div class="form-group">
                    <label for="studentGrade">Grade:</label>
                    <input type="text" id="studentGrade" required>
                </div>
                <div class="form-group">
                    <label for="studentSection">Section:</label>
                    <input type="text" id="studentSection" required>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%;">Start Quiz</button>
            </form>
        </div>

        <!-- Dashboard -->
        <div id="dashboard" class="card dashboard hidden">
            <h2>📊 Student Dashboard</h2>
            <div class="profile-info">
                <div class="info-item">
                    <strong>Name:</strong><br>
                    <span id="displayName"></span>
                </div>
                <div class="info-item">
                    <strong>Grade:</strong><br>
                    <span id="displayGrade"></span>
                </div>
                <div class="info-item">
                    <strong>Section:</strong><br>
                    <span id="displaySection"></span>
                </div>
            </div>
        </div>

        <!-- Quiz Interface -->
        <div id="quizInterface" class="hidden">
            <div class="timer" id="timer">⏰ 10:00</div>
            
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill" style="width: 0%"></div>
            </div>
            
            <div class="card question-card">
                <div id="bonusTime" class="bonus-time hidden">+5 seconds! 🎉</div>
                
                <div class="question-header">
                    <div class="question-number" id="questionNumber">Question 1 of 20</div>
                    <div style="font-weight: 600; color: #FFD700;">Score: <span id="currentScore">0</span>/20</div>
                </div>
                
                <div class="question-text" id="questionText"></div>
                
                <div class="choices" id="choices"></div>
                
                <div id="feedback" class="feedback hidden"></div>
                
                <button id="nextBtn" class="btn btn-primary hidden" style="margin-top: 20px; width: 100%;">Next Question</button>
            </div>
        </div>

        <!-- Results -->
        <div id="results" class="card results hidden">
            <h2>🎯 Quiz Results</h2>
            <div class="score" id="finalScore"></div>
            <div id="resultMessage"></div>
            <div id="resultActions" style="margin-top: 30px;"></div>
        </div>
    </div>

    <script>
        const questions = [
            {
                question: "Which branch of government is responsible for making, amending, and repealing laws?",
                choices: ["Executive branch", "Legislative branch", "Judicial branch", "Local government"],
                correct: 1
            },
            {
                question: "The legislative power of the Philippines is vested in which body?",
                choices: ["Supreme Court", "Malacañang Palace", "Congress of the Philippines", "Commission on Elections"],
                correct: 2
            },
            {
                question: "The Philippine Congress is composed of the Senate and the ________.",
                choices: ["Cabinet", "House of Representatives", "Supreme Court", "Commission on Appointments"],
                correct: 1
            },
            {
                question: "How many senators are elected to the Senate of the Philippines?",
                choices: ["12", "24", "250", "100"],
                correct: 1
            },
            {
                question: "The House of Representatives has not more than how many members?",
                choices: ["100", "150", "200", "250"],
                correct: 3
            },
            {
                question: "What do you call a proposed law that is submitted to Congress for discussion?",
                choices: ["Bill", "Motion", "Resolution", "Statute"],
                correct: 0
            },
            {
                question: "A resolution conveys the principles or opinions of the members of Congress. Which type requires the approval of both Houses and the President's signature?",
                choices: ["Simple resolution", "Concurrent resolution", "Joint resolution", "Special resolution"],
                correct: 2
            },
            {
                question: "Which type of resolution is used for matters affecting both chambers but does not require the President's signature?",
                choices: ["Simple resolution", "Joint resolution", "Concurrent resolution", "National resolution"],
                correct: 2
            },
            {
                question: "Which type of resolution deals only with matters within one chamber and does not need presidential approval?",
                choices: ["Simple resolution", "Joint resolution", "Concurrent resolution", "Legislative resolution"],
                correct: 0
            },
            {
                question: "In which stage of the lawmaking process is a bill read for the first time and assigned to the proper committee?",
                choices: ["First reading", "Second reading", "Third reading", "Approval stage"],
                correct: 0
            },
            {
                question: "Which branch of government is responsible for interpreting laws and settling disputes involving rights that are legally demandable and enforceable?",
                choices: ["Executive Branch", "Legislative Branch", "Judicial Branch", "Local Government Units"],
                correct: 2
            },
            {
                question: "What is the highest court in the Philippines?",
                choices: ["Court of Appeals", "Sandiganbayan", "Regional Trial Court", "Supreme Court"],
                correct: 3
            },
            {
                question: "Which court handles graft and corruption cases involving government officials and employees?",
                choices: ["Court of Tax Appeals", "Sandiganbayan", "Shari'a Court", "Court of Appeals"],
                correct: 1
            },
            {
                question: "The Court of Tax Appeals primarily deals with cases involving?",
                choices: ["Election disputes", "Tax, tariff, and other monetary obligations to the government", "Corruption cases", "Violations of Muslim personal laws"],
                correct: 1
            },
            {
                question: "Which body is responsible for screening and recommending nominees for appointment to the judiciary?",
                choices: ["Commission on Appointments", "Judicial and Bar Council", "Office of the Ombudsman", "Department of Justice"],
                correct: 1
            },
            {
                question: "What principle ensures that judges cannot be removed or have their salaries reduced for political reasons?",
                choices: ["Separation of Powers", "Rule of Law", "Judicial Independence", "Judicial Review"],
                correct: 2
            },
            {
                question: "The Shari'a Courts were established under Presidential Decree No. 1083 to handle cases involving?",
                choices: ["Election offenses", "Tax evasion", "Muslim personal and family laws", "Corporate disputes"],
                correct: 2
            },
            {
                question: "The power of the Supreme Court to declare laws or executive acts unconstitutional is known as?",
                choices: ["Judicial Enforcement", "Judicial Review", "Judicial Appointment", "Judicial Supervision"],
                correct: 1
            },
            {
                question: "Which international organization provides annual data on rule of law and judicial performance across countries?",
                choices: ["United Nations", "World Justice Project", "International Criminal Court", "Transparency International"],
                correct: 1
            },
            {
                question: "According to the 2018 Index of Economic Freedom, which of the following problems plague the Philippine judicial system?",
                choices: ["Speedy trials", "Transparency and efficiency", "Corruption and case delays", "Adequate funding and resources"],
                correct: 2
            }
        ];

        let currentQuestionIndex = 0;
        let score = 0;
        let timeLeft = 600; // 10 minutes in seconds
        let timer;
        let shuffledQuestions = [];
        let studentInfo = {};
        let answered = false;

        function shuffleArray(array) {
            const shuffled = [...array];
            for (let i = shuffled.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
            }
            return shuffled;
        }

        function shuffleChoices(question) {
            const correctAnswer = question.choices[question.correct];
            const shuffledChoices = shuffleArray(question.choices);
            const newCorrectIndex = shuffledChoices.indexOf(correctAnswer);
            
            return {
                ...question,
                choices: shuffledChoices,
                correct: newCorrectIndex
            };
        }

        function initializeQuiz() {
            shuffledQuestions = shuffleArray(questions).map(shuffleChoices);
            currentQuestionIndex = 0;
            score = 0;
            timeLeft = 600;
            answered = false;
            
            document.getElementById('currentScore').textContent = score;
            updateProgress();
            displayQuestion();
            startTimer();
        }

        function startTimer() {
            timer = setInterval(() => {
                timeLeft--;
                updateTimerDisplay();
                
                if (timeLeft <= 0) {
                    clearInterval(timer);
                    endQuiz();
                }
            }, 1000);
        }

        function updateTimerDisplay() {
            const minutes = Math.floor(timeLeft / 60);
            const seconds = timeLeft % 60;
            document.getElementById('timer').textContent = `⏰ ${minutes}:${seconds.toString().padStart(2, '0')}`;
        }

        function updateProgress() {
            const progress = (currentQuestionIndex / shuffledQuestions.length) * 100;
            document.getElementById('progressFill').style.width = `${progress}%`;
        }

        function displayQuestion() {
            if (currentQuestionIndex >= shuffledQuestions.length) {
                endQuiz();
                return;
            }

            const question = shuffledQuestions[currentQuestionIndex];
            answered = false;
            
            document.getElementById('questionNumber').textContent = `Question ${currentQuestionIndex + 1} of 20`;
            document.getElementById('questionText').textContent = question.question;
            
            const choicesContainer = document.getElementById('choices');
            choicesContainer.innerHTML = '';
            
            question.choices.forEach((choice, index) => {
                const choiceElement = document.createElement('div');
                choiceElement.className = 'choice';
                choiceElement.textContent = choice;
                choiceElement.onclick = () => selectAnswer(index);
                choicesContainer.appendChild(choiceElement);
            });
            
            document.getElementById('feedback').classList.add('hidden');
            document.getElementById('nextBtn').classList.add('hidden');
            document.getElementById('bonusTime').classList.add('hidden');
        }

        function selectAnswer(selectedIndex) {
            if (answered) return;
            
            answered = true;
            const question = shuffledQuestions[currentQuestionIndex];
            const choices = document.querySelectorAll('.choice');
            const feedbackElement = document.getElementById('feedback');
            
            choices[selectedIndex].classList.add('selected');
            
            if (selectedIndex === question.correct) {
                choices[selectedIndex].classList.add('correct');
                score++;
                timeLeft += 5; // Add 5 seconds bonus
                
                // Show bonus time animation
                const bonusElement = document.getElementById('bonusTime');
                bonusElement.classList.remove('hidden');
                setTimeout(() => {
                    bonusElement.classList.add('hidden');
                }, 2000);
                
                feedbackElement.textContent = '✅ Correct! Great job!';
                feedbackElement.className = 'feedback correct';
                
                document.getElementById('currentScore').textContent = score;
            } else {
                choices[selectedIndex].classList.add('incorrect');
                
                feedbackElement.textContent = `❌ Incorrect. Try again next time!`;
                feedbackElement.className = 'feedback incorrect';
            }
            
            feedbackElement.classList.remove('hidden');
            
            // Disable all choices
            choices.forEach(choice => {
                choice.style.pointerEvents = 'none';
            });
            
            setTimeout(() => {
                document.getElementById('nextBtn').classList.remove('hidden');
            }, 1500);
        }

        function nextQuestion() {
            currentQuestionIndex++;
            updateProgress();
            displayQuestion();
        }

        function endQuiz() {
            clearInterval(timer);
            
            document.getElementById('quizInterface').classList.add('hidden');
            document.getElementById('results').classList.remove('hidden');
            
            const percentage = (score / shuffledQuestions.length) * 100;
            const passed = percentage >= 80;
            
            const scoreElement = document.getElementById('finalScore');
            scoreElement.textContent = `${score}/${shuffledQuestions.length} (${percentage.toFixed(1)}%)`;
            scoreElement.className = `score ${passed ? 'pass' : 'fail'}`;
            
            const messageElement = document.getElementById('resultMessage');
            const actionsElement = document.getElementById('resultActions');
            
            if (passed) {
                messageElement.innerHTML = `
                    <h3 style="color: #00b894;">🎉 Congratulations! You Passed!</h3>
                    <p>Excellent work! You've demonstrated a solid understanding of the Philippine government structure and judicial system.</p>
                `;
                
                actionsElement.innerHTML = `
                    <button class="btn btn-success" onclick="sendResultsToTeacher()" style="margin-right: 15px;">
                        📧 Send Results to Teacher
                    </button>
                    <button class="btn btn-primary" onclick="retakeQuiz()">
                        🔄 Retake Quiz
                    </button>
                `;
            } else {
                messageElement.innerHTML = `
                    <h3 style="color: #e17055;">📚 Keep Learning!</h3>
                    <p>You need 80% to pass. Don't give up - practice makes perfect!</p>
                `;
                
                actionsElement.innerHTML = `
                    <a href="https://www.youtube.com/@princeyahwetv" target="_blank" rel="noopener noreferrer" class="btn btn-youtube" style="margin-right: 15px;">
                        📺 Subscribe for Study Help
                    </a>
                    <button class="btn btn-primary" onclick="retakeQuiz()">
                        🔄 Retake Quiz
                    </button>
                `;
            }
        }

        function sendResultsToTeacher() {
            const subject = encodeURIComponent(`Quiz Results - ${studentInfo.name}`);
            const body = encodeURIComponent(`
Dear Teacher,

Student Information:
- Name: ${studentInfo.name}
- Grade: ${studentInfo.grade}
- Section: ${studentInfo.section}

Quiz Results:
- Score: ${score}/${shuffledQuestions.length}
- Percentage: ${((score / shuffledQuestions.length) * 100).toFixed(1)}%
- Status: PASSED ✅

The student has successfully completed the PPG Second Quarter Summative Test 1 with a passing grade.

Best regards,
Quiz System
            `);
            
            window.open(`mailto:joel.rodriguez@deped.gov.ph?subject=${subject}&body=${body}`, '_blank');
        }

        function retakeQuiz() {
            document.getElementById('results').classList.add('hidden');
            document.getElementById('dashboard').classList.remove('hidden');
            document.getElementById('quizInterface').classList.remove('hidden');
            
            initializeQuiz();
        }

        // Event Listeners
        document.getElementById('studentForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            studentInfo = {
                name: document.getElementById('studentName').value,
                grade: document.getElementById('studentGrade').value,
                section: document.getElementById('studentSection').value
            };
            
            document.getElementById('displayName').textContent = studentInfo.name;
            document.getElementById('displayGrade').textContent = studentInfo.grade;
            document.getElementById('displaySection').textContent = studentInfo.section;
            
            document.getElementById('registration').classList.add('hidden');
            document.getElementById('dashboard').classList.remove('hidden');
            document.getElementById('quizInterface').classList.remove('hidden');
            
            initializeQuiz();
        });

        document.getElementById('nextBtn').addEventListener('click', nextQuestion);
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'99103d6542d0febc',t:'MTc2MDg3NjUzNC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
