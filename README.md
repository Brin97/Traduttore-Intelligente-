<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Assistente Conversazione Multilingua</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
        }

        .card {
            background: white;
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        h1 {
            color: #667eea;
            font-size: 24px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .language-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .lang-btn {
            padding: 15px 10px;
            border: none;
            border-radius: 12px;
            background: #f0f0f0;
            cursor: pointer;
            font-size: 12px;
            font-weight: 600;
            transition: all 0.3s;
            text-align: center;
        }

        .lang-btn.active {
            background: #667eea;
            color: white;
            transform: scale(1.05);
        }

        .lang-btn:active {
            transform: scale(0.95);
        }

        .flag {
            font-size: 24px;
            display: block;
            margin-bottom: 5px;
        }

        .mode-buttons {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 20px;
        }

        .mode-btn {
            padding: 15px;
            border: none;
            border-radius: 12px;
            background: #f0f0f0;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .mode-btn.auto.active {
            background: #10b981;
            color: white;
        }

        .mode-btn.manual.active {
            background: #8b5cf6;
            color: white;
        }

        .mode-btn:active {
            transform: scale(0.95);
        }

        .mic-container {
            text-align: center;
            padding: 30px;
        }

        .mic-button {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            border: none;
            background: #667eea;
            color: white;
            font-size: 40px;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
        }

        .mic-button:active {
            transform: scale(0.95);
        }

        .mic-button.listening {
            background: #ef4444;
            animation: pulse 1.5s infinite;
        }

        .mic-button.disabled {
            background: #9ca3af;
            cursor: not-allowed;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .mic-status {
            margin-top: 15px;
            font-size: 14px;
            color: #6b7280;
            font-weight: 500;
        }

        .manual-input {
            margin-bottom: 15px;
        }

        textarea {
            width: 100%;
            padding: 15px;
            border: 2px solid #e5e7eb;
            border-radius: 12px;
            font-size: 16px;
            resize: none;
            font-family: inherit;
        }

        textarea:focus {
            outline: none;
            border-color: #8b5cf6;
        }

        .translate-btn {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 12px;
            background: #8b5cf6;
            color: white;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .translate-btn:active {
            transform: scale(0.98);
        }

        .translate-btn:disabled {
            background: #9ca3af;
            cursor: not-allowed;
        }

        .error {
            background: #fee2e2;
            border: 1px solid #fecaca;
            color: #991b1b;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 15px;
            font-size: 14px;
        }

        .conversation-item {
            background: white;
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 15px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .timestamp {
            font-size: 12px;
            color: #9ca3af;
            margin-bottom: 10px;
        }

        .section {
            margin-bottom: 15px;
        }

        .section-title {
            font-size: 12px;
            font-weight: 600;
            color: #6b7280;
            margin-bottom: 5px;
        }

        .section-content {
            padding: 12px;
            border-radius: 8px;
            font-size: 16px;
        }

        .original {
            background: #dbeafe;
            color: #1e40af;
        }

        .translation {
            background: #f3f4f6;
            color: #374151;
        }

        .response {
            background: #d1fae5;
            color: #065f46;
            font-size: 22px;
            font-weight: 700;
            border: 2px solid #10b981;
        }

        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: #9ca3af;
        }

        .empty-icon {
            font-size: 48px;
            margin-bottom: 15px;
        }

        .icon {
            display: inline-block;
            width: 20px;
            height: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <h1>
                <span style="font-size: 32px;">🌍</span>
                Assistente Conversazione
            </h1>

            <div id="error" class="error" style="display: none;"></div>

            <div class="language-grid">
                <button class="lang-btn active" data-lang="en">
                    <span class="flag">🇬🇧</span>
                    Inglese
                </button>
                <button class="lang-btn" data-lang="pt">
                    <span class="flag">🇵🇹</span>
                    Portoghese
                </button>
                <button class="lang-btn" data-lang="fr">
                    <span class="flag">🇫🇷</span>
                    Francese
                </button>
                <button class="lang-btn" data-lang="es">
                    <span class="flag">🇪🇸</span>
                    Spagnolo
                </button>
            </div>

            <div class="mode-buttons">
                <button class="mode-btn auto active" data-mode="auto">
                    <span>🎤</span>
                    Risposta Automatica
                </button>
                <button class="mode-btn manual" data-mode="manual">
                    <span>✍️</span>
                    Traduzione Manuale
                </button>
            </div>

            <div id="autoMode" class="mic-container">
                <button id="micButton" class="mic-button">🎤</button>
                <div id="micStatus" class="mic-status">Premi per ascoltare</div>
            </div>

            <div id="manualMode" style="display: none;">
                <div class="manual-input">
                    <textarea id="manualText" rows="3" placeholder="Scrivi cosa vuoi dire in italiano..."></textarea>
                </div>
                <button id="translateButton" class="translate-btn">Traduci</button>
            </div>
        </div>

        <div id="conversation"></div>

        <div id="emptyState" class="card empty-state">
            <div class="empty-icon">🌍</div>
            <p style="font-size: 16px; margin-bottom: 10px;">Seleziona una lingua e inizia la conversazione</p>
            <p style="font-size: 14px;">Modalità Automatica: ascolta e ricevi suggerimenti<br>Modalità Manuale: scrivi e ottieni la traduzione</p>
        </div>
    </div>

    <script>
        const state = {
            selectedLanguage: 'en',
            mode: 'auto',
            isListening: false,
            isProcessing: false,
            conversation: [],
            recognition: null
        };

        const languages = {
            en: { name: 'English', code: 'en-US', langCode: 'en' },
            pt: { name: 'Portuguese', code: 'pt-PT', langCode: 'pt' },
            fr: { name: 'French', code: 'fr-FR', langCode: 'fr' },
            es: { name: 'Spanish', code: 'es-ES', langCode: 'es' }
        };

        const commonResponses = {
            greeting: { en: 'Hello, how are you?', pt: 'Olá, como está?', fr: 'Bonjour, comment allez-vous?', es: 'Hola, ¿cómo estás?' },
            thanks: { en: 'Thank you very much', pt: 'Muito obrigado', fr: 'Merci beaucoup', es: 'Muchas gracias' },
            yes: { en: 'Yes, of course', pt: 'Sim, claro', fr: 'Oui, bien sûr', es: 'Sí, por supuesto' },
            no: { en: 'No, thank you', pt: 'Não, obrigado', fr: 'Non, merci', es: 'No, gracias' },
            goodbye: { en: 'Goodbye, see you soon', pt: 'Adeus, até breve', fr: 'Au revoir, à bientôt', es: 'Adiós, hasta pronto' }
        };

        function initSpeechRecognition() {
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            
            if (!SpeechRecognition) {
                showError('Il riconoscimento vocale non è supportato. Usa Chrome su Android.');
                return false;
            }

            state.recognition = new SpeechRecognition();
            state.recognition.continuous = false;
            state.recognition.interimResults = false;

            state.recognition.onresult = (event) => {
                const transcript = event.results[0][0].transcript;
                state.isListening = false;
                updateMicButton();
                processTranscript(transcript);
            };

            state.recognition.onerror = (event) => {
                console.error('Speech error:', event.error);
                state.isListening = false;
                updateMicButton();
                if (event.error !== 'no-speech') {
                    showError('Errore microfono: ' + event.error);
                }
            };

            state.recognition.onend = () => {
                state.isListening = false;
                updateMicButton();
            };

            return true;
        }

        async function translateText(text, fromLang, toLang) {
            const url = `https://api.mymemory.translated.net/get?q=${encodeURIComponent(text)}&langpair=${fromLang}|${toLang}`;
            
            try {
                const response = await fetch(url);
                const data = await response.json();
                
                if (data.responseStatus === 200) {
                    return data.responseData.translatedText;
                } else {
                    throw new Error('Translation failed');
                }
            } catch (error) {
                console.error('Translation error:', error);
                return text;
            }
        }

        function suggestResponse(text) {
            const lowerText = text.toLowerCase();
            const lang = state.selectedLanguage;
            
            if (lowerText.includes('hello') || lowerText.includes('hi') || lowerText.includes('olá') || lowerText.includes('bonjour') || lowerText.includes('hola')) {
                return commonResponses.greeting[lang];
            } else if (lowerText.includes('thank') || lowerText.includes('obrigad') || lowerText.includes('merci') || lowerText.includes('graci')) {
                return commonResponses.yes[lang];
            } else if (lowerText.includes('bye') || lowerText.includes('adeus') || lowerText.includes('au revoir') || lowerText.includes('adiós')) {
                return commonResponses.goodbye[lang];
            } else {
                return commonResponses.yes[lang];
            }
        }

        async function processTranscript(transcript) {
            state.isProcessing = true;
            updateMicStatus('Elaborazione...');

            try {
                const langCode = languages[state.selectedLanguage].langCode;
                const translation = await translateText(transcript, langCode, 'it');
                const response = suggestResponse(transcript);

                addConversation({
                    original: transcript,
                    translation: translation,
                    response: response,
                    timestamp: new Date().toLocaleTimeString('it-IT', { hour: '2-digit', minute: '2-digit' })
                });

                hideError();
            } catch (error) {
                showError('Errore durante l\'elaborazione');
            }

            state.isProcessing = false;
            updateMicButton();
        }

        async function processManualInput() {
            const text = document.getElementById('manualText').value.trim();
            if (!text) return;

            state.isProcessing = true;
            document.getElementById('translateButton').disabled = true;
            document.getElementById('translateButton').textContent = 'Traduzione...';

            try {
                const langCode = languages[state.selectedLanguage].langCode;
                const translation = await translateText(text, 'it', langCode);

                addConversation({
                    original: text,
                    translation: '(Modalità manuale)',
                    response: translation,
                    timestamp: new Date().toLocaleTimeString('it-IT', { hour: '2-digit', minute: '2-digit' }),
                    isManual: true
                });

                document.getElementById('manualText').value = '';
                hideError();
            } catch (error) {
                showError('Errore durante la traduzione');
            }

            state.isProcessing = false;
            document.getElementById('translateButton').disabled = false;
            document.getElementById('translateButton').textContent = 'Traduci';
        }

        function addConversation(item) {
            state.conversation.unshift(item);
            renderConversation();
        }

        function renderConversation() {
            const container = document.getElementById('conversation');
            const emptyState = document.getElementById('emptyState');

            if (state.conversation.length === 0) {
                container.innerHTML = '';
                emptyState.style.display = 'block';
                return;
            }

            emptyState.style.display = 'none';
            
            container.innerHTML = state.conversation.map(item => `
                <div class="conversation-item">
                    <div class="timestamp">${item.timestamp}</div>
                    
                    ${!item.isManual ? `
                        <div class="section">
                            <div class="section-title">Ha detto:</div>
                            <div class="section-content original">${item.original}</div>
                        </div>
                        
                        <div class="section">
                            <div class="section-title">Traduzione:</div>
                            <div class="section-content translation">${item.translation}</div>
                        </div>
                    ` : ''}
                    
                    <div class="section">
                        <div class="section-title">${item.isManual ? '📝 TUA TRADUZIONE (da ripetere):' : '✅ RIPETI QUESTA RISPOSTA:'}</div>
                        <div class="section-content response">${item.response}</div>
                    </div>
                </div>
            `).join('');
        }

        function updateMicButton() {
            const button = document.getElementById('micButton');
            const status = document.getElementById('micStatus');
            
            if (state.isProcessing) {
                button.classList.add('disabled');
                button.disabled = true;
                status.textContent = 'Elaborazione...';
            } else if (state.isListening) {
                button.classList.add('listening');
                button.classList.remove('disabled');
                button.textContent = '🔴';
                status.textContent = 'Ascolto in corso...';
            } else {
                button.classList.remove('listening', 'disabled');
                button.disabled = false;
                button.textContent = '🎤';
                status.textContent = 'Premi per ascoltare';
            }
        }

        function updateMicStatus(text) {
            document.getElementById('micStatus').textContent = text;
        }

        function showError(message) {
            const errorDiv = document.getElementById('error');
            errorDiv.textContent = message;
            errorDiv.style.display = 'block';
        }

        function hideError() {
            document.getElementById('error').style.display = 'none';
        }

        document.querySelectorAll('.lang-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.lang-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                state.selectedLanguage = btn.dataset.lang;
                hideError();
            });
        });

        document.querySelectorAll('.mode-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.mode-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                state.mode = btn.dataset.mode;
                
                if (state.mode === 'auto') {
                    document.getElementById('autoMode').style.display = 'block';
                    document.getElementById('manualMode').style.display = 'none';
                } else {
                    document.getElementById('autoMode').style.display = 'none';
                    document.getElementById('manualMode').style.display = 'block';
                }
                hideError();
            });
        });

        document.getElementById('micButton').addEventListener('click', () => {
            if (state.isProcessing) return;
            
            if (state.isListening) {
                state.recognition.stop();
            } else {
                if (!state.recognition && !initSpeechRecognition()) {
                    return;
                }
                
                try {
                    state.recognition.lang = languages[state.selectedLanguage].code;
                    state.recognition.start();
                    state.isListening = true;
                    updateMicButton();
                    hideError();
                } catch (error) {
                    showError('Errore avvio microfono');
                }
            }
        });

        document.getElementById('translateButton').addEventListener('click', processManualInput);

        document.getElementById('manualText').addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                processManualInput();
            }
        });

        initSpeechRecognition();
    </script>
</body>
</html>
