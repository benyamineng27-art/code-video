/**
 * BENANG YANG JUJUR - komposisi (kode saja, tanpa render animasi)
 * Lomba: 180 Seconds Against Corruption | HAKORDIA 2026
 * Sumber timestamp: SRT ElevenLabs (Zephlyn). Durasi total 111.6 detik.
 * Semua waktu dalam DETIK. "at" pada visual/sfx/music = relatif terhadap awal adegan.
 */

const composition = {
  title: "Benang Yang Jujur",
  width: 1920,
  height: 1080,
  fps: 30,
  duration: 111.6,
  audio: { voiceover: "ElevenLabs_Zephlyn_vo.mp3", volume: 1.0 },
  palette: {
    gold: "#F4A62A", orange: "#E8742C", cream: "#FBE3B0",
    ink: "#1B1530", blue: "#2E2A55", brick: "#B23A2E", bone: "#F5EFE0",
  },

  // ===== SUBTITLE (dari SRT, ejaan sudah dikoreksi) =====
  cues: [
    { id: 1,  start: 0.096,   end: 2.765,   text: "Di tanah kami, di Nusa Tenggara Timur," },
    { id: 2,  start: 2.835,   end: 6.720,   text: "orang tua mengajarkan satu hal sebelum kami bisa membaca," },
    { id: 3,  start: 7.293,   end: 9.400,   text: "bahwa hidup itu seperti tenun." },
    { id: 4,  start: 9.984,   end: 13.384,  text: "Satu benang menentukan seluruh kain." },
    { id: 5,  start: 14.112,  end: 16.980,  text: "Hari itu hari ujian, Ina sudah belajar," },
    { id: 6,  start: 17.042,  end: 21.512,  text: "tapi tidak semalam suntuk seperti yang ia janjikan pada dirinya sendiri." },
    { id: 7,  start: 21.512,  end: 27.142,  text: "Soal-soal itu terasa seperti hutan tanpa jalan, dan di saat seperti itu," },
    { id: 8,  start: 27.215,  end: 29.692,  text: "godaan selalu datang paling dekat." },
    { id: 9,  start: 29.692,  end: 33.212,  text: "Dari bangku belakang, Yos menyodorkan secarik kertas." },
    { id: 10, start: 33.212,  end: 36.790,  text: "Katanya, \"Ale lihat saja, katong semua juga begitu.\"" },
    { id: 11, start: 36.862,  end: 40.512,  text: "Kalimat itu terdengar ringan, seperti angin sabana." },
    { id: 12, start: 40.800,  end: 42.289,  text: "Tapi justru dari kalimat" },
    { id: 13, start: 42.351,  end: 45.888,  text: "yang ringan itulah korupsi pertama kali belajar berjalan." },
    { id: 14, start: 46.368,  end: 48.021,  text: "Ina teringat suara Mama," },
    { id: 15, start: 48.090,  end: 52.608,  text: "\"Anak, satu benang yang bengkok akan terlihat di seluruh kain." },
    { id: 16, start: 52.888,  end: 58.128,  text: "Kalau kau tenun dengan jujur, kainmu akan kuat dan namamu tidak akan malu.\"" },
    { id: 17, start: 58.408,  end: 63.308,  text: "Ina menarik tangannya, ia tersenyum dan berkata pelan, \"Beta tidak mau.\"" },
    { id: 18, start: 63.508,  end: 67.308,  text: "Bukan karena takut ketahuan, tapi karena ia tahu siapa dirinya." },
    { id: 19, start: 67.568,  end: 72.808,  text: "Jujur itu kadang membuat nilai kecil, tapi tidak pernah membuat hati kecil." },
    { id: 20, start: 73.068,  end: 74.320,  text: "Waktu berjalan," },
    { id: 21, start: 74.400,  end: 77.584,  text: "dan pilihan-pilihan kecil itu tumbuh menjadi jalan." },
    { id: 22, start: 77.584,  end: 82.864,  text: "Satu jembatan dibangun dengan curang dan anak-anak kampung berhenti di tepi sungai." },
    { id: 23, start: 82.864,  end: 87.344,  text: "Satu jembatan dibangun dengan jujur dan masa depan menyeberang dengan berani." },
    { id: 24, start: 87.344,  end: 89.864,  text: "Korupsi tidak selalu dimulai dari uang." },
    { id: 25, start: 89.864,  end: 92.016,  text: "Ia dimulai dari satu contekan," },
    { id: 26, start: 92.086,  end: 95.904,  text: "satu kebohongan kecil, dan satu diam yang kita biarkan." },
    { id: 27, start: 95.904,  end: 97.792,  text: "Kami anak muda Nusa Tenggara Timur." },
    { id: 28, start: 97.848,  end: 100.624, text: "Kami tidak menunggu dewasa untuk menjadi jujur." },
    { id: 29, start: 100.624, end: 103.408, text: "Integritas dimulai dari diri sendiri." },
    { id: 30, start: 103.488, end: 105.228, text: "Jadi katakan bersama dengan beta." },
    { id: 31, start: 105.228, end: 106.288, text: "Stop menyontek," },
    { id: 32, start: 106.288, end: 107.328, text: "stop berbohong," },
    { id: 33, start: 107.328, end: 108.488, text: "stop korupsi." },
    { id: 34, start: 108.488, end: 111.528, text: "Satu kejujuran untuk masa depan bangsa." },
  ],

  // ===== ADEGAN =====
  scenes: [
    {
      id: "s1", name: "Pagi di Kampung - Benang Mama", start: 0, end: 14.1, cues: [1, 4],
      visual: [
        { at: 0.0, action: "fadeIn", target: "black", dur: 1.0 },
        { at: 0.5, action: "rise", target: "sun", from: "below_hill", to: "sky", dur: 11 },
        { at: 2.0, action: "show", target: "lontar_silhouette" },
        { at: 3.0, action: "grow", target: "tenun_cloth", dur: 9 },
        { at: 11.0, action: "enter", target: "ina_uniform", from: "right", dur: 3 },
      ],
      sfx: [
        { at: 0.0, sound: "ambience_angin_sabana", loop: true, volume: 0.3 },
        { at: 3.0, sound: "ayam_berkokok", volume: 0.4 },
        { at: 8.0, sound: "alat_tenun_tak_tak", loop: true, volume: 0.2 },
      ],
      music: { at: 0, track: "sasando_lembut", volume: 0.35 },
    },
    {
      id: "s2", name: "Hari Ujian", start: 14.1, end: 29.69, cues: [5, 8],
      visual: [
        { at: 0.0, action: "transition", type: "motif_tenun_wipe", dur: 0.8 },
        { at: 0.8, action: "show", target: "classroom_window_light" },
        { at: 3.0, action: "show", target: "ina_desk_exam_paper" },
        { at: 8.0, action: "spin", target: "wall_clock_hand", loop: true },
        { at: 11.0, action: "grow", target: "shadow_temptation", to: 0.8, dur: 4.5 },
      ],
      sfx: [
        { at: 0.0, sound: "whoosh_kain_tenun", volume: 0.5 },
        { at: 1.0, sound: "ambience_kelas_kipas", loop: true, volume: 0.2 },
        { at: 4.0, sound: "jam_tik_tik", loop: true, volume: 0.3 },
        { at: 11.0, sound: "detak_jantung_pelan", loop: true, volume: 0.3 },
      ],
      music: { at: 0, track: "sasando_minor_drone", volume: 0.3 },
    },
    {
      id: "s3", name: "Godaan di Bangku Belakang", start: 29.69, end: 46.37, cues: [9, 13],
      visual: [
        { at: 0.0, action: "show", target: "yos_back_bench_half_shadow" },
        { at: 3.5, action: "slide", target: "paper_glow", from: "yos", to: "ina_desk", dur: 10 },
        { at: 3.5, action: "scale", target: "shadow_temptation", from: 0.8, to: 1.5, dur: 12 },
        { at: 8.0, action: "dim", target: "window_light", to: 0.4, dur: 6 },
        { at: 10.0, action: "move", target: "ina_hand", to: "paper", dur: 5 },
      ],
      sfx: [
        { at: 0.0, sound: "kertas_srek", volume: 0.5 },
        { at: 3.0, sound: "bisikan_reverb_bertumpuk", loop: true, volume: 0.25 },
        { at: 10.0, sound: "detak_jantung_cepat", loop: true, volume: 0.45 },
        { at: 15.5, sound: "silence_cut", dur: 0.5 },
      ],
      music: { at: 0, track: "drone_gelap", volume: 0.3, fadeOutAt: 12 },
    },
    {
      id: "s4", name: "Ingatan tentang Benang Tenun", start: 46.37, end: 58.4, cues: [14, 16],
      visual: [
        { at: 0.0, action: "fadeFrom", target: "white_warm", dur: 1.0 },
        { at: 0.5, action: "show", target: "mama_ina_kecil_teras" },
        { at: 2.5, action: "show", target: "crooked_red_thread" },
        { at: 3.5, action: "show", target: "cloth_crack" },
        { at: 8.0, action: "heal", target: "cloth_crack", dur: 2 },
        { at: 9.0, action: "glow", target: "tenun_cloth", color: "gold", dur: 3 },
      ],
      sfx: [
        { at: 0.0, sound: "sasando_naik_hangat", volume: 0.4 },
        { at: 2.5, sound: "benang_tret", volume: 0.5 },
        { at: 3.5, sound: "kain_retak_krek", volume: 0.4 },
        { at: 5.0, sound: "alat_tenun_tak_tak", loop: true, volume: 0.2 },
        { at: 9.0, sound: "chime_harmoni", volume: 0.4 },
      ],
      music: { at: 0, track: "sasando_hangat", volume: 0.4 },
    },
    {
      id: "s5", name: "Keberanian Menolak", start: 58.4, end: 73.07, cues: [17, 19],
      visual: [
        { at: 0.0, action: "move", target: "ina_hand", to: "away_from_paper", dur: 1.5 },
        { at: 2.0, action: "expand", target: "window_light", to: 1.3, dur: 8 },
        { at: 2.5, action: "shrink", target: "shadow_temptation", to: 0.2, dur: 6 },
        { at: 5.0, action: "fadeOut", target: "shadow_eyes", dur: 1 },
        { at: 5.0, action: "write", target: "ina_gold_writing", dur: 9 },
        { at: 11.0, action: "lower", target: "yos_head", dur: 2 },
      ],
      sfx: [
        { at: 0.0, sound: "nafas_panjang_ina", volume: 0.4 },
        { at: 2.0, sound: "chime_lembut", volume: 0.4 },
        { at: 5.0, sound: "kain_retak_krssk", volume: 0.5 },
        { at: 5.5, sound: "goresan_pensil", loop: true, volume: 0.35 },
      ],
      music: { at: 0, track: "harapan_membesar", volume: 0.4, swellTo: 0.6, swellAt: 8 },
    },
    {
      id: "s6", name: "Masa Depan Dua Jembatan", start: 73.07, end: 95.9, cues: [20, 26],
      visual: [
        { at: 0.0, action: "transition", type: "kertas_ke_kain_tenun", dur: 1.0 },
        { at: 4.5, action: "show", target: "split_screen_diagonal", dominant: "left_dark" },
        { at: 4.5, action: "show", target: "bridge_cracked_kids_waiting" },
        { at: 9.8, action: "slideDivider", to: "center", dur: 1.7 },
        { at: 9.8, action: "show", target: "bridge_gold_kids_crossing" },
        { at: 14.3, action: "slideDivider", to: "left_edge", dur: 7.5 },
      ],
      sfx: [
        { at: 0.0, sound: "whoosh_kain_tenun", volume: 0.5 },
        { at: 4.5, sound: "beton_retak_batu_jatuh", volume: 0.4 },
        { at: 4.5, sound: "angin_kering", loop: true, volume: 0.25 },
        { at: 9.8, sound: "tawa_anak_langkah_air", loop: true, volume: 0.4 },
      ],
      music: { at: 0, track: "sasando_koor_humming", volume: 0.4 },
    },
    {
      id: "s7", name: "Penutup - Satu Kejujuran", start: 95.9, end: 111.6, cues: [27, 34],
      visual: [
        { at: 0.0, action: "show", target: "youth_row_on_hill_tenun" },
        { at: 0.0, action: "rise", target: "sun", dur: 12 },
        { at: 4.7, action: "weave", target: "gold_threads_to_sky", dur: 8 },
      ],
      text: [
        { at: 0.1, until: 4.7, text: "Berani jujur. Berani menolak korupsi.", size: 64, y: 160, color: "bone" },
        { at: 4.7, until: 12.5, text: "Integritas dimulai dari diri sendiri.", size: 64, y: 160, color: "bone" },
        { at: 9.3, until: 12.5, text: "STOP MENYONTEK", size: 72, y: 400, color: "gold" },
        { at: 10.4, until: 12.5, text: "STOP BERBOHONG", size: 72, y: 500, color: "gold" },
        { at: 11.4, until: 12.5, text: "STOP KORUPSI", size: 72, y: 600, color: "gold" },
        { at: 12.5, until: 15.7, text: "SATU KEJUJURAN", size: 96, y: 480, color: "gold" },
        { at: 12.9, until: 15.7, text: "UNTUK MASA DEPAN BANGSA", size: 96, y: 600, color: "cream" },
        { at: 13.7, until: 15.7, text: "Generasi Muda Pelopor Antikorupsi - HAKORDIA 2026", size: 40, y: 720, color: "bone" },
      ],
      sfx: [
        { at: 0.0, sound: "humming_koor", volume: 0.4 },
        { at: 8.5, sound: "benang_bertaut_ting", volume: 0.4 },
        { at: 13.0, sound: "sasando_nada_panjang", volume: 0.4 },
        { at: 15.0, sound: "alat_tenun_tak_akhir", volume: 0.5 },
      ],
      music: { at: 0, track: "puncak_lalu_hening", volume: 0.5, fadeOutAt: 13.5 },
    },
  ],
};

// ===== HELPER: ratakan jadi timeline absolut (detik) =====
function buildTimeline(c) {
  const events = [];
  c.cues.forEach(q => events.push({ t: q.start, type: "subtitle", id: q.id, end: q.end, text: q.text }));
  c.scenes.forEach(s => {
    events.push({ t: s.start, type: "scene", id: s.id, name: s.name, end: s.end });
    (s.visual || []).forEach(v => events.push({ t: s.start + v.at, type: "visual", scene: s.id, ...v }));
    (s.sfx || []).forEach(f => events.push({ t: s.start + f.at, type: "sfx", scene: s.id, ...f }));
    (s.text || []).forEach(x => events.push({ t: s.start + x.at, type: "text", scene: s.id, ...x, until: s.start + x.until }));
    if (s.music) events.push({ t: s.start + s.music.at, type: "music", scene: s.id, ...s.music });
  });
  return events.sort((a, b) => a.t - b.t);
}

// ===== HELPER: ekspor SRT/WebVTT dari cues =====
const ts = (s, sep) => {
  const ms = Math.round(s * 1000), p = (n, l = 2) => String(n).padStart(l, "0");
  return `${p(Math.floor(ms / 3600000))}:${p(Math.floor(ms / 60000) % 60)}:${p(Math.floor(ms / 1000) % 60)}${sep}${p(ms % 1000, 3)}`;
};
const toSRT = c => c.cues.map(q => `${q.id}\n${ts(q.start, ",")} --> ${ts(q.end, ",")}\n${q.text}\n`).join("\n");
const toVTT = c => "WEBVTT\n\n" + c.cues.map(q => `${ts(q.start, ".")} --> ${ts(q.end, ".")}\n${q.text}\n`).join("\n");

// ===== HELPER: ambil state pada detik t =====
const at = (c, t) => ({
  scene: c.scenes.find(s => t >= s.start && t < s.end) || c.scenes[c.scenes.length - 1],
  subtitle: c.cues.find(q => t >= q.start && t < q.end) || null,
  events: buildTimeline(c).filter(e => e.t <= t),
});

if (typeof module !== "undefined") module.exports = { composition, buildTimeline, toSRT, toVTT, at };
if (typeof window !== "undefined") Object.assign(window, { composition, buildTimeline, toSRT, toVTT, at });
