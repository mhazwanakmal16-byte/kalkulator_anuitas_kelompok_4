# kalkulator_anuitas_kelompok_4
Kelompok 4:Hazwan,Devgio,fira,laila,
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="description" content="Kalkulator anuitas online buatan Laila dan Kelompok 4 untuk menghitung anuitas biasa, dimuka, ditunda, dan simulasi cicilan dengan akurat.">
<title>Kalkulator Anuitas Lengkap</title>
<style>
:root{--bg:#eef2f6;--panel:#fff;--ink:#1d2939;--muted:#667085;--line:#d7dee8;--blue:#2457a7;--blue2:#eaf1ff;--red:#b42318}
*{box-sizing:border-box}body{margin:0;background:var(--bg);font:15px/1.45 system-ui,-apple-system,Segoe UI,Roboto,Arial;color:var(--ink)}
header{background:#fff;border-bottom:1px solid var(--line);padding:18px 22px;text-align:center}h1{font-size:22px;margin:0 0 4px}header p{margin:0;color:var(--muted);font-size:13px}
main{max-width:1500px;margin:20px auto;padding:0 16px 30px}.grid{display:grid;grid-template-columns:repeat(3,minmax(260px,1fr)) minmax(260px,1.05fr);gap:14px;align-items:start}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:16px;box-shadow:0 2px 8px #1822300a;min-width:0}
.panel h2{font-size:16px;text-align:center;margin:0 0 14px;padding:10px;background:#f3f5f8;border-radius:8px}
select,input,button{font:inherit}select,input{width:100%;padding:9px 10px;border:1px solid #c8d1dc;border-radius:7px;background:white;color:var(--ink);min-width:0}
select:focus,input:focus{outline:2px solid #b8cdfa;border-color:var(--blue)}
.selects{display:grid;gap:8px;margin-bottom:14px}.fields{display:grid;gap:9px}
.field{display:grid;grid-template-columns:1fr 135px;gap:8px;align-items:center}.field label{font-size:13px;color:#344054}.field input{text-align:right}
.rate-group, .period-group{display:grid;grid-template-columns:1fr 92px;gap:4px}
.rate-group select, .period-group select{padding:9px 4px;font-size:12px}
.field .unknown{border-color:var(--blue);background:var(--blue2);font-weight:700}
.actions{display:flex;gap:8px;margin-top:14px}.actions button, .primary{border:0;border-radius:7px;padding:10px 14px;cursor:pointer;font-weight:600}.primary{background:var(--blue);color:white;flex:1}.reset{background:#edf0f4;color:#344054}
.result{font-size:26px;font-weight:750;text-align:center;padding:18px 8px;background:#f7f9fc;border:1px solid var(--line);border-radius:9px;overflow-wrap:anywhere;margin-bottom:14px}
.result small{display:block;font-size:12px;color:var(--muted);font-weight:500;margin-top:4px}
.chart-wrap{height:250px;border:1px solid var(--line);border-radius:8px;padding:8px}.chart-wrap canvas{width:100%;height:100%}
.status{font-size:13px;min-height:38px;margin-top:10px;color:var(--muted)}.status.error{color:var(--red)}
.formula{margin-top:12px;padding:11px;background:#f7f9fc;border-radius:8px;font-size:12px;color:#475467}
.note{font-size:12px;color:var(--muted);margin:12px 2px 0}
@media print {
  header, .selects, .actions, .reset, button:not(#printBtn), .chart-wrap { display: none !important; }
  body { background: white; color: black; }
  .panel { border: none; box-shadow: none; padding: 0; }
  .result { border: 2px solid #000; font-size: 24px; padding: 20px; margin-top: 20px; }
  #printBtn { display: none; }
}
@media(max-width:1100px){.grid{grid-template-columns:repeat(2,minmax(260px,1fr))}}
@media(max-width:650px){main{padding:0 10px 20px;margin:12px auto}.grid{grid-template-columns:1fr}.panel{padding:13px}.field{grid-template-columns:1fr 145px}}
</style>
</head>
<body>
<header><h1>KALKULATOR ANUITAS</h1><p>Anuitas Biasa · Anuitas Dimuka · Anuitas Ditunda</p></header>
<main>
<div class="grid">
<section class="panel" id="ordinary">
<h2>ANUITAS BIASA</h2>
<div class="selects">
  <select class="unknown" aria-label="Variabel yang dihitung">
    <option value="PV">Hitung Nilai Sekarang (PV)</option>
    <option value="FV">Hitung Nilai Masa Depan (FV)</option>
    <option value="PMT">Hitung Cicilan / Angsuran (PMT)</option>
    <option value="n">Hitung Jumlah Periode (n)</option>
    <option value="i">Hitung Suku Bunga (i)</option>
  </select>
</div>
<div class="fields"></div>
<div class="actions"><button class="primary">HITUNG</button><button class="reset">RESET</button></div>
<div class="status" aria-live="polite">Pilih variabel yang ingin dicari, lalu isi variabel lainnya.</div>
<div class="formula">Pembayaran terjadi pada setiap akhir periode.</div>
</section>

<section class="panel" id="due">
<h2>ANUITAS DIMUKA</h2>
<div class="selects">
  <select class="unknown" aria-label="Variabel yang dihitung">
    <option value="PV">Hitung Nilai Sekarang (PV)</option>
    <option value="FV">Hitung Nilai Masa Depan (FV)</option>
    <option value="PMT">Hitung Cicilan / Angsuran (PMT)</option>
    <option value="n">Hitung Jumlah Periode (n)</option>
    <option value="i">Hitung Suku Bunga (i)</option>
  </select>
</div>
<div class="fields"></div>
<div class="actions"><button class="primary">HITUNG</button><button class="reset">RESET</button></div>
<div class="status" aria-live="polite">Pilih variabel yang ingin dicari, lalu isi variabel lainnya.</div>
<div class="formula">Pembayaran pertama terjadi sekarang (awal periode).</div>
</section>

<section class="panel" id="deferred">
<h2>ANUITAS DITUNDA</h2>
<div class="selects">
  <select class="unknown" aria-label="Variabel yang dihitung">
    <option value="PV">Hitung Nilai Sekarang (PV)</option>
    <option value="FV">Hitung Nilai Masa Depan (FV)</option>
    <option value="PMT">Hitung Cicilan / Angsuran (PMT)</option>
    <option value="n">Hitung Jumlah Periode (n)</option>
    <option value="i">Hitung Suku Bunga (i)</option>
    <option value="m">Hitung Masa Penundaan (m)</option>
  </select>
</div>
<div class="fields"></div>
<div class="actions"><button class="primary">HITUNG</button><button class="reset">RESET</button></div>
<div class="status" aria-live="polite">Pilih variabel yang ingin dicari, lalu isi variabel lainnya.</div>
<div class="formula">Penundaan m periode: pembayaran pertama terjadi pada akhir periode ke-(m+1).</div>
</section>

<section class="panel">
<h2>HASIL & GRAFIK</h2>
<div class="result" id="result">—<small>Hasil perhitungan akan tampil di sini</small></div>
<button class="primary" id="printBtn" onclick="window.print()" style="margin-bottom: 12px; width: 100%;">🖨️ CETAK / PRINT HASIL</button>
<div class="chart-wrap"><canvas id="chart"></canvas></div>
<div class="status" id="globalStatus">Grafik arus kas akan muncul setelah perhitungan.</div>
<div class="formula">Kolom FV (Nilai Masa Depan) dapat diabaikan (dikosongkan atau bernilai 0) jika tidak diperlukan dalam perhitungan pinjaman/cicilan biasa.</div>
</section>
</div>
<p class="note">Catatan: Nilai Sekarang (PV) dihitung pada waktu saat ini. Untuk anuitas ditunda, Nilai Masa Depan (FV) ditampilkan pada akhir periode pembayaran terakhir.</p>
</main>

<script>
const names = {
  PV: "Nilai Sekarang (PV)",
  FV: "Nilai Masa Depan (FV)",
  PMT: "Cicilan / Angsuran (PMT)",
  n: "Jumlah Periode (n)",
  i: "Suku Bunga (i)",
  m: "Masa Penundaan (m)"
};
const moneyKeys = ["PV", "FV", "PMT"];
const panels = [...document.querySelectorAll(".panel[id]")];
let last = null;

function fmt(x) {
  return Number(x).toLocaleString("id-ID", { maximumFractionDigits: 2 });
}

function formatThousandInput(str) {
  let clean = str.replace(/[^0-9,]/g, "");
  let parts = clean.split(",");
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ".");
  return parts.length > 1 ? parts[0] + "," + parts[1] : parts[0];
}

function parseIndoNumber(str) {
  if (!str) return 0; // Jika kosong/diabaikan, anggap 0
  let clean = str.replace(/\./g, "").replace(/,/g, ".");
  let num = Number(clean);
  return Number.isFinite(num) ? num : 0;
}

function annuityFactor(i, n) {
  if (Math.abs(i) < 1e-10) return n;
  return (1 - Math.pow(1 + i, -n)) / i;
}

function futureFactor(i, n) {
  if (Math.abs(i) < 1e-10) return n;
  return (Math.pow(1 + i, n) - 1) / i;
}

function calcPV(type, p) {
  let a = annuityFactor(p.i, p.n);
  return p.PMT * a * (type === "due" ? 1 + p.i : 1) / (type === "deferred" ? Math.pow(1 + p.i, p.m) : 1);
}

function calcFV(type, p) {
  let a = futureFactor(p.i, p.n);
  return p.PMT * a * (type === "due" ? 1 + p.i : 1);
}

function solveRoot(fn, target, lo, hi) {
  let f = x => fn(x) - target, fl = f(lo), fh = f(hi);
  if (!Number.isFinite(fl) || !Number.isFinite(fh) || fl * fh > 0)
    throw Error("Tidak ditemukan solusi. Periksa kembali angka yang dimasukkan.");
  for (let k = 0; k < 180; k++) {
    let mid = (lo + hi) / 2, fm = f(mid);
    if (Math.abs(fm) < 1e-10 * Math.max(1, Math.abs(target))) return mid;
    if (fl * fm <= 0) { hi = mid; fh = fm; } else { lo = mid; fl = fm; }
  }
  return (lo + hi) / 2;
}

function solve(panel, type) {
  const unknown = panel.querySelector("select.unknown").value;
  const ratePeriod = panel.querySelector(".rate-period") ? panel.querySelector(".rate-period").value : "monthly";
  const nPeriod = panel.querySelector(".n-period") ? panel.querySelector(".n-period").value : "monthly";
  const vals = {};

  for (const inp of panel.querySelectorAll("input")) {
    let k = inp.dataset.key;
    if (k !== unknown) {
      // Jika kolom FV kosong, izinkan diabaikan (dianggap 0 atau tidak wajib untuk rumus PV/PMT standar)
      if (k === "FV" && inp.value.trim() === "") {
        vals[k] = 0;
        continue;
      }
      let v = parseIndoNumber(inp.value);
      if (inp.value.trim() === "" && k !== "FV")
        throw Error("Isi semua kolom yang diperlukan dengan angka valid.");
      vals[k] = v;
    }
  }

  const required = (unknown === "m" ? ["PV", "PMT", "n", "i"]
    : unknown === "PV" || unknown === "FV" ? ["PMT", "n", "i", ...(type === "deferred" ? ["m"] : [])]
    : unknown === "PMT" ? ["PV", "n", "i", ...(type === "deferred" ? ["m"] : [])]
    : unknown === "n" ? ["PV", "PMT", "i", ...(type === "deferred" ? ["m"] : [])]
    : ["PV", "PMT", "n", ...(type === "deferred" ? ["m"] : [])]);

  for (let k of required) if (vals[k] === undefined) throw Error("Ada variabel yang belum diisi.");

  if (vals.n !== undefined && unknown !== "n") {
    vals.n = nPeriod === "yearly" ? vals.n * 12 : vals.n;
  }
  if (vals.m !== undefined && unknown !== "m" && type === "deferred") {
    vals.m = nPeriod === "yearly" ? vals.m * 12 : vals.m;
  }

  if (vals.n !== undefined && vals.n <= 0) throw Error("Jumlah periode harus lebih dari 0.");
  if (vals.m !== undefined && vals.m < 0) throw Error("Masa penundaan tidak boleh negatif.");

  let effectiveRate = vals.i !== undefined ? (ratePeriod === "yearly" ? (vals.i / 12) / 100 : vals.i / 100) : 0;
  if (vals.i !== undefined && effectiveRate <= -1) throw Error("Suku bunga terlalu kecil.");

  let p = { ...vals, i: effectiveRate };
  let ans;

  if (unknown === "PV") ans = calcPV(type, p);
  else if (unknown === "FV") ans = calcFV(type, p);
  else if (unknown === "PMT") {
    let factor = calcPV(type, { ...p, PMT: 1 });
    if (Math.abs(factor) < 1e-14) throw Error("Tidak dapat menghitung cicilan dari input ini.");
    ans = vals.PV / factor;
  } else if (unknown === "n") {
    let target = vals.PV, factor = type === "deferred" ? Math.pow(1 + p.i, p.m) : 1;
    let due = type === "due" ? 1 + p.i : 1;
    let ratio = target / (vals.PMT * due / factor);
    if (Math.abs(p.i) < 1e-10) ans = ratio;
    else {
      let q = 1 - p.i * ratio;
      if (q <= 0) throw Error("Tidak ada solusi periode yang valid untuk nilai tersebut.");
      ans = -Math.log(q) / Math.log(1 + p.i);
    }
    if (!Number.isFinite(ans) || ans <= 0) throw Error("Periode tidak memiliki solusi positif.");
    if (nPeriod === "yearly") ans = ans / 12;
  } else if (unknown === "m") {
    if (type !== "deferred") throw Error("Penundaan hanya untuk anuitas ditunda.");
    if (p.i === 0) throw Error("Jika bunga 0%, masa penundaan tidak dapat ditentukan.");
    let base = vals.PMT * annuityFactor(p.i, vals.n);
    ans = Math.log(base / vals.PV) / Math.log(1 + p.i);
    if (!Number.isFinite(ans) || ans < 0) throw Error("Tidak ditemukan masa penundaan yang valid.");
    if (nPeriod === "yearly") ans = ans / 12;
  } else if (unknown === "i") {
    const target = vals.PV, n = vals.n, m = vals.m || 0, pmt = vals.PMT;
    let f = i => pmt * annuityFactor(i, n) * (type === "due" ? 1 + i : 1) / (type === "deferred" ? Math.pow(1 + i, m) : 1);
    let monthlyRate = solveRoot(f, target, -0.999, 10) * 100;
    ans = ratePeriod === "yearly" ? monthlyRate * 12 : monthlyRate;
  }

  if (!Number.isFinite(ans)) throw Error("Hasil tidak terdefinisi. Periksa kembali input.");
  return { unknown, ans, params: { ...p, i: p.i }, type, ratePeriod, nPeriod };
}

function build(panel, type) {
  const sel = panel.querySelector("select.unknown"), wrap = panel.querySelector(".fields");
  function render() {
    let unknown = sel.value;
    let keys = type === "deferred" ? ["PV", "FV", "PMT", "n", "i", "m"] : ["PV", "FV", "PMT", "n", "i"];
    wrap.innerHTML = keys.map(k => {
      let isOptional = (k === "FV" && unknown !== "FV");
      if (k === "i") {
        return `<div class="field">
          <label for="${panel.id}-${k}">${names[k]} (%)</label>
          <div class="rate-group">
            <input id="${panel.id}-${k}" data-key="${k}" type="text" inputmode="decimal" value="0" ${k === unknown ? 'class="unknown" placeholder="Dicari" disabled' : ''}>
            <select class="rate-period" aria-label="Periode bunga">
              <option value="monthly">Per Bulan</option>
              <option value="yearly">Per Tahun</option>
            </select>
          </div>
        </div>`;
      }
      if (k === "n" || (k === "m" && type === "deferred")) {
        return `<div class="field">
          <label for="${panel.id}-${k}">${names[k]}</label>
          <div class="period-group">
            <input id="${panel.id}-${k}" data-key="${k}" type="text" inputmode="decimal" value="0" ${k === unknown ? 'class="unknown" placeholder="Dicari" disabled' : ''}>
            <select class="n-period" aria-label="Satuan periode">
              <option value="monthly">Bulan</option>
              <option value="yearly">Tahun</option>
            </select>
          </div>
        </div>`;
      }
      return `<div class="field">
        <label for="${panel.id}-${k}">${names[k]} ${isOptional ? '<span style="font-size:11px; color:#667085;">(Opsional)</span>' : ''}</label>
        <input id="${panel.id}-${k}" data-key="${k}" type="text" inputmode="decimal" value="${k === 'FV' ? '' : '0'}" placeholder="${isOptional ? 'Bisa dikosongkan' : ''}" ${k === unknown ? 'class="unknown" placeholder="Dicari" disabled' : ''}>
      </div>`;
    }).join("");

    wrap.querySelectorAll("input").forEach(inp => {
      inp.addEventListener("input", () => {
        if (moneyKeys.includes(inp.dataset.key)) {
          inp.value = formatThousandInput(inp.value);
        }
      });
    });
  }

  sel.addEventListener("change", render);
  render();

  panel.querySelector(".reset").addEventListener("click", () => {
    sel.value = "PV";
    render();
    panel.querySelector(".status").className = "status";
    panel.querySelector(".status").textContent = "Formulir berhasil direset.";
  });

  panel.querySelector(".primary").addEventListener("click", () => {
    try {
      let out = solve(panel, type);
      let unit = "";
      if (out.unknown === "i") {
        unit = `% (${out.ratePeriod === "yearly" ? "Per Tahun" : "Per Bulan"})`;
      } else if (out.unknown === "n" || out.unknown === "m") {
        unit = ` (${out.nPeriod === "yearly" ? "Tahun" : "Bulan"})`;
      }
      let prefix = moneyKeys.includes(out.unknown) ? "Rp " : "";
      panel.querySelector(".status").className = "status";
      panel.querySelector(".status").textContent = `${names[out.unknown]} = ${prefix}${fmt(out.ans)}${unit}`;
      document.getElementById("result").innerHTML = `${prefix}${fmt(out.ans)}${unit}<small>${names[out.unknown]} · ${panel.querySelector("h2").textContent}</small>`;
      document.getElementById("globalStatus").textContent = "Grafik menunjukkan arus kas pembayaran per periode.";
      drawChart(out);
      last = out;
    } catch (e) {
      panel.querySelector(".status").className = "status error";
      panel.querySelector(".status").textContent = e.message;
    }
  });
}

build(panels[0], "ordinary");
build(panels[1], "due");
build(panels[2], "deferred");

function drawChart(out) {
  const c = document.getElementById("chart"), ctx = c.getContext("2d"), dpr = window.devicePixelRatio || 1, w = c.clientWidth, h = c.clientHeight;
  c.width = w * dpr; c.height = h * dpr; ctx.scale(dpr, dpr); ctx.clearRect(0, 0, w, h);
  const p = out.params, n = Math.max(1, Math.min(40, Math.ceil(p.n || 8))), m = out.type === "deferred" ? Math.round(p.m || 0) : 0;
  const start = out.type === "due" ? 0 : m + 1, values = Array.from({ length: n }, (_, j) => ({ t: start + j, v: p.PMT || 0 }));
  const max = Math.max(1, ...values.map(x => Math.abs(x.v))), left = 55, right = 10, top = 12, bottom = 28, plotW = w - left - right, plotH = h - top - bottom;
  ctx.strokeStyle = "#cbd5e1"; ctx.lineWidth = 1; ctx.beginPath(); ctx.moveTo(left, top); ctx.lineTo(left, top + plotH); ctx.lineTo(w - right, top + plotH); ctx.stroke();
  ctx.fillStyle = "#667085"; ctx.font = "10px system-ui"; ctx.fillText(fmt(max), 3, top + 7); ctx.fillText("0", 35, top + plotH + 3);
  const gap = plotW / values.length, bw = Math.max(2, gap * .55);
  values.forEach((x, j) => {
    let bh = Math.abs(x.v) / max * (plotH - 8), xx = left + j * gap + (gap - bw) / 2;
    ctx.fillStyle = "#3974c6"; ctx.fillRect(xx, top + plotH - bh, bw, bh);
    ctx.fillStyle = "#667085"; if (values.length <= 15) ctx.fillText(String(x.t), xx, h - 9);
  });
}
window.addEventListener("resize", () => { if (last) drawChart(last); });
</script>
</body>
</html>
