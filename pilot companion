<!-- Weather Voice Readout Options -->
<div style="margin-top:15px;">
  <label><input type="checkbox" id="voiceReadout" onchange="toggleVoiceReadout()"> 🎙️ Speak Weather Updates</label><br>

  <label for="weatherFilter">Filter Voice Output:</label>
  <select id="weatherFilter">
    <option value="both">METAR + TAF</option>
    <option value="metar">METAR Only</option>
    <option value="taf">TAF Only</option>
  </select>
  <br><br>

  <!-- Weather Voice Controls -->
  <label for="weatherRate">🔊 Weather Voice Speed: <span id="weatherRateValue">1.0</span>x</label><br>
  <input type="range" id="weatherRate" min="0.5" max="2" step="0.1" value="1"><br><br>

  <label for="weatherPitch">🎶 Weather Voice Pitch: <span id="weatherPitchValue">1.0</span></label><br>
  <input type="range" id="weatherPitch" min="0.5" max="2" step="0.1" value="1"><br><br>

  <!-- Weather Voice Selection -->
  <label for="weatherVoice">🎤 Weather Voice Selection:</label><br>
  <select id="weatherVoice"></select>
</div>

<script>
  let voiceReadoutEnabled = false;
  let weatherRate = 1.0;
  let weatherPitch = 1.0;
  let selectedWeatherVoice = null;

  function toggleVoiceReadout() {
    voiceReadoutEnabled = document.getElementById("voiceReadout").checked;
    if (voiceReadoutEnabled) {
      alert("Weather voice readout enabled.");
    } else {
      alert("Weather voice readout disabled.");
    }
  }

  // Populate weather voice dropdown
  function loadWeatherVoices() {
    const voices = speechSynthesis.getVoices();
    const select = document.getElementById("weatherVoice");
    select.innerHTML = "";
    voices.forEach((voice, i) => {
      const option = document.createElement("option");
      option.value = i;
      option.textContent = voice.name + " (" + voice.lang + ")";
      select.appendChild(option);
    });
    if (voices.length > 0) {
      selectedWeatherVoice = voices[0];
    }
  }
  speechSynthesis.onvoiceschanged = loadWeatherVoices;

  // Handle selection
  document.getElementById("weatherVoice").addEventListener("change", (e) => {
    const voices = speechSynthesis.getVoices();
    selectedWeatherVoice = voices[e.target.value];
  });

  // Update sliders
  const rateSlider = document.getElementById("weatherRate");
  const rateValue = document.getElementById("weatherRateValue");
  rateSlider.addEventListener("input", () => {
    weatherRate = parseFloat(rateSlider.value);
    rateValue.textContent = weatherRate.toFixed(1);
  });

  const pitchSlider = document.getElementById("weatherPitch");
  const pitchValue = document.getElementById("weatherPitchValue");
  pitchSlider.addEventListener("input", () => {
    weatherPitch = parseFloat(pitchSlider.value);
    pitchValue.textContent = weatherPitch.toFixed(1);
  });

  async function getWeather() {
    const code = document.getElementById("airportCode").value.trim().toUpperCase();
    if (!code) {
      document.getElementById("weatherResult").textContent = "Please enter or select a valid ICAO code.";
      return;
    }

    try {
      const metarUrl = `https://aviationweather.gov/api/data/metar?ids=${code}&format=json`;
      const tafUrl   = `https://aviationweather.gov/api/data/taf?ids=${code}&format=json`;

      const [metarResp, tafResp] = await Promise.all([fetch(metarUrl), fetch(tafUrl)]);
      if (!metarResp.ok || !tafResp.ok) throw new Error("Network error");

      const metarData = await metarResp.json();
      const tafData   = await tafResp.json();

      let output = "";
      let metarText = "";
      let tafText = "";

      if (metarData && metarData.length > 0) {
        metarText = `METAR for ${code}: ${metarData[0].raw_text}`;
        output += metarText + "\n\n";
      } else {
        metarText = `No METAR found for ${code}.`;
        output += metarText + "\n\n";
      }

      if (tafData && tafData.length > 0) {
        tafText = `TAF for ${code}: ${tafData[0].raw_text}`;
        output += tafText;
      } else {
        tafText = `No TAF found for ${code}.`;
        output += tafText;
      }

      document.getElementById("weatherResult").textContent = output;
      updateTimestamp();

      // Voice readout with filter + controls + voice selection
      if (voiceReadoutEnabled && 'speechSynthesis' in window) {
        const filter = document.getElementById("weatherFilter").value;
        let speakText = "";
        if (filter === "metar") speakText = metarText;
        else if (filter === "taf") speakText = tafText;
        else speakText = metarText + " " + tafText;

        const utterance = new SpeechSynthesisUtterance(speakText);
        utterance.rate = weatherRate;
        utterance.pitch = weatherPitch;
        if (selectedWeatherVoice) utterance.voice = selectedWeatherVoice;
        speechSynthesis.speak(utterance);
      }

      // Save recent searches
      let recent = JSON.parse(localStorage.getItem("recentSearches")) || [];
      recent.unshift(code);
      recent = [...new Set(recent)];
      if (recent.length > 5) recent = recent.slice(0, 5);
      localStorage.setItem("recentSearches", JSON.stringify(recent));
      loadRecent();
    } catch (err) {
      document.getElementById("weatherResult").textContent = "Error fetching weather data.";
    }
  }
</script>
