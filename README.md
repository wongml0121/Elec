<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>閉合電路 - 互動演示簡報 (AI 全能版)</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;700&family=ZCOOL+KuaiLe&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --primary: #003366;
            --accent: #FFD700;
            --bg: #F4F7F6;
            --glow: #FFF700;
            --danger: #FF4D4D;
            --ai-color: #8E44AD;
        }

        body {
            margin: 0;
            background-color: #2C3E50;
            font-family: 'Noto Sans TC', sans-serif;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        #presentation {
            width: 1280px;
            height: 720px;
            background: var(--bg);
            position: relative;
            box-shadow: 0 20px 50px rgba(0,0,0,0.5);
            overflow: hidden;
        }

        .slide {
            position: absolute;
            top: 0; left: 0;
            width: 100%; height: 100%;
            padding: 60px;
            box-sizing: border-box;
            display: none;
            opacity: 0;
            transition: opacity 0.5s ease;
        }

        .slide.active {
            display: flex;
            flex-direction: column;
            opacity: 1;
        }

        .progress-bar {
            position: absolute;
            top: 0; left: 0;
            height: 6px;
            background: var(--accent);
            transition: width 0.3s ease;
            z-index: 100;
        }

        .slide-title {
            font-size: 48px;
            color: var(--primary);
            border-bottom: 4px solid var(--accent);
            padding-bottom: 10px;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .ai-btn {
            background: var(--ai-color);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            font-weight: bold;
            font-size: 18px;
            margin: 5px;
        }

        .ai-response-box {
            margin-top: 20px;
            padding: 20px;
            background: #fdf2ff;
            border: 2px solid var(--ai-color);
            border-radius: 12px;
            display: none;
            max-height: 250px;
            overflow-y: auto;
            font-style: italic;
            box-shadow: 0 4px 10px rgba(142, 68, 173, 0.1);
        }

        .card-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 40px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            transform: translateY(30px);
            opacity: 0;
            transition: all 0.5s ease;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .card.show { transform: translateY(0); opacity: 1; }

        .bulb { font-size: 80px; color: #ccc; transition: 0.3s; cursor: pointer; }
        .bulb.on { color: var(--glow); text-shadow: 0 0 30px var(--glow); }

        .controls {
            position: absolute;
            bottom: 30px; right: 30px;
            display: flex; gap: 15px;
        }

        .btn {
            width: 50px; height: 50px;
            border-radius: 50%;
            border: none;
            background: white;
            color: var(--primary);
            cursor: pointer;
            display: flex; justify-content: center; align-items: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .loading-spinner {
            display: none;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 100% { transform: rotate(360deg); } }

        .audio-player { display: none; }
    </style>
</head>
<body>

<div id="presentation">
    <div class="progress-bar" id="progress"></div>

    <!-- Slide 1: Welcome -->
    <div class="slide active" id="s1">
        <div style="text-align: center; margin: auto;">
            <h1 style="font-size: 70px; color: var(--primary);">✨ 智慧電力實驗室</h1>
            <h3 style="color: var(--text-light);">閉合電路：串聯與並聯的奧秘</h3>
            <div style="margin-top: 40px;">
                <button class="ai-btn" onclick="playIntroTTS()">
                    <i class="fa-solid fa-volume-high"></i> ✨ 聽聽科學小精靈的歡迎語
                </button>
            </div>
            <audio id="tts-audio" class="audio-player"></audio>
        </div>
    </div>

    <!-- Slide 2: AI Diagnostic -->
    <div class="slide" id="s2">
        <div class="slide-title"><i class="fa-solid fa-microchip"></i> ✨ AI 電路診斷助手</div>
        <div class="content-area">
            <p style="font-size: 22px;">在練習繪圖時，學生是否有以下困擾？</p>
            <div style="display: flex; gap: 20px;">
                <textarea id="diagInput" placeholder="描述學生的電路圖錯誤（例如：導線沒連上電池、燈泡畫在兩條並排的導線上...）" style="flex: 1; padding: 15px; border-radius: 10px; border: 1px solid #ccc; font-size: 18px;"></textarea>
                <button class="ai-btn" onclick="askGemini('diagnostic')">
                    ✨ AI 診斷分析 <i class="fa-solid fa-spinner loading-spinner" id="spin-diag"></i>
                </button>
            </div>
            <div id="aiResponse-diagnostic" class="ai-response-box"></div>
        </div>
    </div>

    <!-- Slide 3: Task Discussion -->
    <div class="slide" id="s3">
        <div class="slide-title"><i class="fa-solid fa-users"></i> 小組討論：路徑的選擇</div>
        <div class="content-area">
            <div class="card-grid">
                <div class="card" id="c1">
                    <i class="fa-solid fa-lightbulb bulb" onclick="this.classList.toggle('on')"></i>
                    <h4>串聯設計</h4>
                    <p>如果其中一個燈泡壞了...</p>
                </div>
                <div class="card" id="c2">
                    <i class="fa-solid fa-share-nodes" style="font-size: 50px; color: var(--ai-color);"></i>
                    <h4>並聯設計</h4>
                    <p>如果增加更多燈泡...</p>
                </div>
                <div class="card" id="c3">
                    <button class="ai-btn" onclick="askGemini('brainstorm')">
                        ✨ AI 提供創意案例 <i class="fa-solid fa-spinner loading-spinner" id="spin-brain"></i>
                    </button>
                </div>
            </div>
            <div id="aiResponse-brainstorm" class="ai-response-box"></div>
        </div>
    </div>

    <!-- Slide 4: AI Life Challenge -->
    <div class="slide" id="s4">
        <div class="slide-title"><i class="fa-solid fa-city"></i> ✨ AI 城市電力大挑戰</div>
        <div style="text-align: center; margin: auto;">
            <p style="font-size: 24px;">點擊生成一個發生在城市裡的電路問題，小組比拼誰最快解決！</p>
            <button class="ai-btn" style="font-size: 26px; padding: 20px 40px;" onclick="askGemini('cityChallenge')">
                ✨ 啟動城市挑戰 <i class="fa-solid fa-spinner loading-spinner" id="spin-city"></i>
            </button>
            <div id="aiResponse-cityChallenge" class="ai-response-box" style="display:block; min-height: 150px; font-size: 22px; background: white;">
                等待老師啟動挑戰...
            </div>
        </div>
    </div>

    <!-- Slide 5: Summary with TTS -->
    <div class="slide" id="s5">
        <div class="slide-title"><i class="fa-solid fa-flag-checkered"></i> 課程總結</div>
        <div class="content-area" style="text-align: center;">
            <div class="card-grid">
                <div class="card show"><b>串聯</b>：路徑單一，互相牽連</div>
                <div class="card show"><b>並聯</b>：分路運作，獨立自由</div>
                <div class="card show"><b>安全</b>：珍惜電力，預防短路</div>
            </div>
            <div style="margin-top: 40px;">
                <button class="ai-btn" onclick="playSummaryTTS()">
                    <i class="fa-solid fa-wand-magic-sparkles"></i> ✨ 聽聽 AI 小精靈的總結筆記
                </button>
            </div>
        </div>
    </div>

    <!-- Controls -->
    <div class="controls">
        <button class="btn" onclick="prevSlide()"><i class="fa-solid fa-chevron-left"></i></button>
        <button class="btn" onclick="nextSlide()"><i class="fa-solid fa-chevron-right"></i></button>
    </div>
</div>

<script>
    let currentSlide = 1;
    const totalSlides = 5;
    const apiKey = ""; // Runtime provides the key

    function showSlide(n) {
        document.querySelectorAll('.slide').forEach(s => s.classList.remove('active'));
        document.getElementById('s' + n).classList.add('active');
        const cards = document.getElementById('s' + n).querySelectorAll('.card');
        cards.forEach((c, index) => setTimeout(() => c.classList.add('show'), index * 150));
        document.getElementById('progress').style.width = (n / totalSlides) * 100 + '%';
    }

    function nextSlide() { if (currentSlide < totalSlides) { currentSlide++; showSlide(currentSlide); } }
    function prevSlide() { if (currentSlide > 1) { currentSlide--; showSlide(currentSlide); } }

    // --- Gemini API 整合 (文字生成) ---
    async function askGemini(type) {
        const spin = document.getElementById(`spin-${type.substring(0,4)}`) || document.getElementById(`spin-city`);
        const box = document.getElementById(`aiResponse-${type}`);
        const input = document.getElementById('diagInput')?.value || "";

        spin.style.display = 'inline-block';
        box.style.display = 'block';
        box.innerText = "✨ AI 正在運用電力思考中...";

        let prompt = "";
        if (type === 'diagnostic') prompt = `學生在繪畫閉合電路圖時遇到了這個問題：\"${input}\"。請用親切的小學老師語氣，指出錯誤的原因，並給予糾正建議。限120字。`;
        else if (type === 'brainstorm') prompt = "請提供一個與眾不同的並聯電路創意應用例子，適合小學生在課室嘗試的。";
        else if (type === 'cityChallenge') prompt = "請生成一個有關城市照明或交通燈故障的電力挑戰題，要求學生判斷是哪種電路連接方式出了問題，並給出解法。50字以內。";

        try {
            const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
            });
            const data = await response.json();
            box.innerText = data.candidates?.[0]?.content?.parts?.[0]?.text || "連線不穩，請手動解釋。";
        } catch (e) {
            box.innerText = "發生錯誤，可能是短路了！請稍後再試。";
        } finally { spin.style.display = 'none'; }
    }

    // --- Gemini API 整合 (TTS 語音合成) ---
    async function playTTS(text) {
        const payload = {
            contents: [{ parts: [{ text: text }] }],
            generationConfig: {
                responseModalities: ["AUDIO"],
                speechConfig: { voiceConfig: { prebuiltVoiceConfig: { voiceName: "Puck" } } }
            },
            model: "gemini-2.5-flash-preview-tts"
        };

        try {
            const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            const data = await response.json();
            const pcmBase64 = data.candidates?.[0]?.content?.parts?.[0]?.inlineData?.data;
            if (pcmBase64) {
                playWavFromPcm(pcmBase64, 24000); // 假設採樣率
            }
        } catch (e) { console.error("TTS 失敗", e); }
    }

    function playWavFromPcm(base64, sampleRate) {
        const pcmData = Uint8Array.from(atob(base64), c => c.charCodeAt(0));
        const wavHeader = createWavHeader(pcmData.length, sampleRate);
        const wavBlob = new Blob([wavHeader, pcmData], { type: 'audio/wav' });
        const url = URL.createObjectURL(wavBlob);
        const audio = document.getElementById('tts-audio');
        audio.src = url;
        audio.play();
    }

    function createWavHeader(dataLength, sampleRate) {
        const header = new ArrayBuffer(44);
        const view = new DataView(header);
        const writeString = (offset, string) => { for (let i = 0; i < string.length; i++) view.setUint8(offset + i, string.charCodeAt(i)); };
        writeString(0, 'RIFF');
        view.setUint32(4, 36 + dataLength, true);
        writeString(8, 'WAVE');
        writeString(12, 'fmt ');
        view.setUint32(16, 16, true);
        view.setUint16(20, 1, true);
        view.setUint16(22, 1, true);
        view.setUint32(24, sampleRate, true);
        view.setUint32(28, sampleRate * 2, true);
        view.setUint16(32, 2, true);
        view.setUint16(34, 16, true);
        writeString(36, 'data');
        view.setUint32(40, dataLength, true);
        return header;
    }

    function playIntroTTS() { playTTS("Say cheerfully in Cantonese: 各位同學大家好，歡迎來到智慧電力實驗室。我是科學小精靈。今天我們要一起探索電路的奧秘，準備好連接你的第一條路徑了嗎？"); }
    function playSummaryTTS() { playTTS("Say in a warm voice in Cantonese: 辛苦大家了。今天我們學會了串聯是一條路，並聯是多條路。記得，安全使用電力，就是保護我們寶貴的資源。下課。"); }

    showSlide(1);
</script>

</body>
</html>
