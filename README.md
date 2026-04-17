// === package.json ===
{
  "name": "fb-post-app",
  "version": "1.8.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.2.0",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  }
}

// === app/layout.js ===
export const metadata = {
  title: 'Kartki dla mamy',
  description: 'Animacje + kwiaty + muzyka 💖'
}

export default function RootLayout({ children }) {
  return (
    <html lang="pl">
      <body>{children}</body>
    </html>
  )
}

// === app/page.js ===
'use client'

import { useState, useEffect, useRef } from 'react'

const TYPES = [
  { key: 'morning', label: '☀️ Dzień dobry' },
  { key: 'night', label: '🌙 Dobranoc' },
  { key: 'birthday', label: '🎂 Urodziny' },
  { key: 'name', label: '🌸 Imieniny' },
  { key: 'holiday', label: '🎄 Święta' }
]

const STYLES = [
  { key: 'normal', label: '💖 Klasyczny' },
  { key: 'religious', label: '🙏 Religijny' }
]

function Flower() {
  const left = Math.random() * 100
  const duration = 6 + Math.random() * 6
  const size = 16 + Math.random() * 20
  const delay = Math.random() * 5

  return (
    <div
      className="flower"
      style={{
        left: `${left}%`,
        animationDuration: `${duration}s`,
        fontSize: `${size}px`,
        animationDelay: `${delay}s`
      }}
    >
      🌸
    </div>
  )
}

export default function Home() {
  const [preview, setPreview] = useState({ text: '', image: '' })
  const [loading, setLoading] = useState(false)
  const [style, setStyle] = useState('normal')
  const [flowers, setFlowers] = useState([])
  const [musicOn, setMusicOn] = useState(false)
  const audioRef = useRef(null)

  useEffect(() => {
    setFlowers(Array.from({ length: 12 }))
  }, [])

  const toggleMusic = () => {
    if (!audioRef.current) return

    if (musicOn) {
      audioRef.current.pause()
    } else {
      audioRef.current.play()
    }

    setMusicOn(!musicOn)
  }

  const speak = (text) => {
    if (!('speechSynthesis' in window)) return
    const u = new SpeechSynthesisUtterance(text)
    u.lang = 'pl-PL'
    u.rate = 0.9
    window.speechSynthesis.cancel()
    window.speechSynthesis.speak(u)
  }

  const handleClick = async (type) => {
    setLoading(true)

    const res = await fetch('/api/generate', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ type, style })
    })

    const data = await res.json()
    setPreview(data)

    try {
      await navigator.clipboard.writeText(data.text)
    } catch {}

    speak(data.text)

    alert('Kartka gotowa 💖')
    window.open('https://www.facebook.com', '_blank')

    setLoading(false)
  }

  const download = (url) => {
    const a = document.createElement('a')
    a.href = url
    a.download = 'kartka.png'
    a.click()
  }

  return (
    <main className="min-h-screen bg-gradient-to-b from-pink-50 via-white to-purple-50 flex flex-col items-center gap-4 p-4 animated-bg overflow-hidden">

      {/* 🌸 FLOWERS */}
      <div className="flowers-layer">
        {flowers.map((_, i) => (
          <Flower key={i} />
        ))}
      </div>

      {/* 🎵 MUSIC */}
      <audio
        ref={audioRef}
        loop
        src="https://cdn.pixabay.com/audio/2022/10/16/audio_12b0c2d2a2.mp3"
      />

      <div className="flex gap-2 z-10 items-center">
        <h1 className="text-2xl font-bold shimmer">✨ Kartki dla mamy ✨</h1>
        <button
          onClick={toggleMusic}
          className="px-3 py-2 rounded-xl bg-indigo-500 text-white"
        >
          {musicOn ? '🔊 Muzyka ON' : '🔇 Muzyka OFF'}
        </button>
      </div>

      {/* STYLE */}
      <div className="flex gap-2 z-10">
        {STYLES.map(s => (
          <button
            key={s.key}
            onClick={() => setStyle(s.key)}
            className={`px-4 py-2 rounded-xl transition-all duration-300 ${style === s.key ? 'bg-purple-500 text-white scale-105' : 'bg-gray-200'}`}
          >
            {s.label}
          </button>
        ))}
      </div>

      {/* BUTTONS */}
      <div className="w-full max-w-md grid gap-3 z-10">
        {TYPES.map(t => (
          <button
            key={t.key}
            onClick={() => handleClick(t.key)}
            className="animated-button h-20 text-xl rounded-2xl bg-pink-500 text-white shadow-lg"
          >
            {loading ? 'Tworzę magiczną kartkę...' : t.label}
          </button>
        ))}
      </div>

      {/* PREVIEW */}
      {preview.image && (
        <div className="w-full max-w-md bg-white rounded-3xl shadow-xl p-4 card-float z-10">
          <img src={preview.image} className="rounded-2xl w-full" />

          <p className="mt-3 text-lg whitespace-pre-line fade-in">
            {preview.text}
          </p>

          <div className="flex gap-2 mt-3">
            <button onClick={() => navigator.clipboard.writeText(preview.text)} className="flex-1 py-3 rounded-xl bg-blue-500 text-white hover-scale">
              📋 Kopiuj
            </button>

            <button onClick={() => speak(preview.text)} className="flex-1 py-3 rounded-xl bg-green-500 text-white hover-scale">
              🔊 Odsłuchaj
            </button>
          </div>

          <button onClick={() => download(preview.image)} className="mt-3 w-full py-3 rounded-xl bg-purple-500 text-white hover-scale">
            📥 Pobierz obrazek
          </button>
        </div>
      )}
    </main>
  )
}

// === app/api/generate/route.js === (bez zmian)
export async function POST(req) {
  const { type, style } = await req.json()

  const base = {
    morning: 'Napisz krótki napis na kartkę na dzień dobry po polsku z emoji',
    night: 'Napisz krótki napis na kartkę na dobranoc po polsku z emoji',
    birthday: 'Napisz krótkie życzenia urodzinowe po polsku z emoji',
    name: 'Napisz krótkie życzenia imieninowe po polsku z emoji',
    holiday: 'Napisz krótki napis na kartkę świąteczną po polsku z emoji'
  }

  const styleText = style === 'religious'
    ? 'Styl religijny, błogosławieństwa, ciepły duchowy ton'
    : 'Styl klasyczny, ciepły i rodzinny'

  const textRes = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${process.env.OPENAI_API_KEY}`
    },
    body: JSON.stringify({
      model: 'gpt-4o-mini',
      messages: [{ role: 'user', content: base[type] + ' ' + styleText }]
    })
  })

  const textData = await textRes.json()
  const text = textData.choices[0].message.content

  const imageRes = await fetch('https://api.openai.com/v1/images/generations', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${process.env.OPENAI_API_KEY}`
    },
    body: JSON.stringify({
      model: 'gpt-image-1',
      prompt: `Piękna kartka, pastelowe kolory, delikatny klimat, ${styleText}, napis: "${text}"`,
      size: '1024x1024'
    })
  })

  const imageData = await imageRes.json()
  const image = imageData.data?.[0]?.url || ''

  return Response.json({ text, image })
}

// === CSS (bez zmian + muzyka nie wymaga CSS)

// === NOWOŚĆ ===
// 🎵 muzyka w tle (toggle ON/OFF)
// ✔ autoplay blokowany → user kliknięcie wymagane
// ✔ loop + streaming audio
// ✔ kontrola w UI

// === URUCHOM ===
// npm install
// npm run dev
