# jarvis-desktop.-
const { exec } = require("child_process");
const vosk = require("vosk");
const mic = require("mic");
const fs = require("fs");

vosk.setLogLevel(0);

// путь к модели Vosk (RU или UA)
const MODEL_PATH = "models/ru";

if (!fs.existsSync(MODEL_PATH)) {
  alert("Нет модели речи! Скачай модель Vosk и положи её в models/ru");
}

const model = new vosk.Model(MODEL_PATH);

document.getElementById("listen").onclick = () => {
  const rec = new vosk.Recognizer({ model: model, sampleRate: 16000 });
  const microphone = mic({
    rate: "16000",
    channels: "1",
    device: "default"
  });

  const stream = microphone.getAudioStream();
  stream.on("data", (data) => {
    if (rec.acceptWaveform(data)) {
      const res = JSON.parse(rec.result());
      if (res.text) {
        document.getElementById("text").innerText = res.text;
        handleCommand(res.text);
      }
    }
  });

  microphone.start();
};

// обработка команд
function handleCommand(text) {
  if (!text.includes("джарвис") && !text.includes("джарвіс")) return;

  const cmd = text.replace("джарвис", "").replace("джарвіс", "").trim();

  if (cmd.startsWith("открой ")) {
    const app = cmd.replace("открой ", "").trim();
    openApp(app);

  } else if (cmd.startsWith("поиск ") || cmd.startsWith("пошук ")) {
    const query = cmd.replace("поиск ", "").replace("пошук ", "").trim();
    openBrowser(`https://www.google.com/search?q=${encodeURIComponent(query)}`);
    speak(`Ищу ${query}`);

  } else if (cmd.startsWith("ссылка ")) {
    const link = cmd.replace("ссылка ", "").trim();
    openBrowser(link);
    speak("Открываю ссылку");

  } else if (cmd.includes("который час") || cmd.includes("котра година")) {
    const now = new Date();
    speak(`Сейчас ${now.getHours()}:${now.getMinutes()}`);

  } else {
    speak("Не понимаю команду");
  }
}

// запуск приложений (Linux/ChromeOS Crostini)
function openApp(name) {
  // пример: "firefox", "vlc", "gedit"
  exec(name, (err) => {
    if (err) {
      speak(`Не удалось открыть ${name}`);
    } else {
      speak(`Открываю ${name}`);
    }
  });
}

// открытие ссылки/поиска в браузере
function openBrowser(url) {
  exec(`xdg-open "${url}"`);
}

// синтез речи
function speak(text) {
  const synth = window.speechSynthesis;
  const utter = new SpeechSynthesisUtterance(text);
  utter.lang = "ru-RU";
  synth.speak(utter);
}
