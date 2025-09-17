<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Aplikasi Prediksi Angka Offline</title>
  <style>
    body{font-family:Arial, sans-serif;margin:18px;background:#f7f8fb;color:#111}
    .card{background:#fff;border-radius:12px;padding:18px;box-shadow:0 4px 12px rgba(0,0,0,0.08);max-width:900px;margin:0 auto}
    h1{font-size:20px;margin:0 0 8px}
    label{display:block;margin-top:12px;font-weight:600}
    textarea,input{width:100%;padding:10px;border-radius:8px;border:1px solid #ccc;box-sizing:border-box;margin-top:6px}
    .row{display:flex;gap:10px;flex-wrap:wrap}
    .col{flex:1;min-width:160px}
    button{margin-top:12px;padding:10px 14px;border-radius:8px;border:0;background:#444;color:#fff;font-weight:600;cursor:pointer}
    .result-list{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
    .chip{background:#eee;padding:8px 12px;border-radius:999px;font-weight:700}
    .footer{margin-top:14px;font-size:13px;color:#555}
  </style>
</head>
<body>
  <div class="card">
    <h1>Aplikasi Prediksi Angka (Offline)</h1>
    <label>Data historis (pisahkan dengan koma atau newline)</label>
    <textarea id="history" rows="4" placeholder="Contoh: 4006, 4012, 3998"></textarea>

    <div class="row">
      <div class="col">
        <label>Jumlah digit output</label>
        <input id="digits" type="number" min="1" max="6" value="4" />
      </div>
      <div class="col">
        <label>Jumlah hasil acak</label>
        <input id="count" type="number" min="1" max="500" value="10" />
      </div>
    </div>

    <div class="row">
      <button id="btnNoDup">Prediksi Tanpa Kembar</button>
      <button id="btnWithDup">Prediksi Dengan Kembar</button>
      <button id="btnAll">Prediksi Gabungan</button>
      <button id="btnTop">Top Prediksi (Histori)</button>
    </div>

    <label>Hasil</label>
    <div id="result" class="result-list"></div>

    <div class="footer">
      Catatan: "Top Prediksi (Histori)" menampilkan angka-angka valid berdasarkan histori, minimal 5 hasil. Tombol lain tidak dipengaruhi histori.
    </div>
  </div>

  <script>
    function parseHistory(text){
      if(!text) return [];
      return text.split(/[,\n]+/).map(s=>s.trim()).filter(Boolean).map(n=>parseInt(n,10)).filter(x=>!isNaN(x));
    }
    function padNumber(n,digits){return n.toString().padStart(digits,'0');}
    function unique(arr){return [...new Set(arr)];}
    function getDigits(num,digits){return padNumber(num,digits).split('').map(x=>parseInt(x,10));}
    function hasDuplicateDigits(num,digits){const ds=getDigits(num,digits);return new Set(ds).size !== ds.length;}
    function digitalRoot(n){while(n>9) n=[...n.toString()].reduce((a,b)=>a+ +b,0);return n;}
    function group12(twoDigits){return ((twoDigits-1)%12)+1;}
    function shuffle(array){let a=[...array];for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];} return a;}
    function generateAll(digits, allowDup){
      const max=Math.pow(10,digits); const nums=[];
      for(let i=0;i<max;i++){if(!allowDup && hasDuplicateDigits(i,digits)) continue;nums.push(i);}
      return shuffle(nums);
    }

    function filterByHistory(candidates, history, digits){
      if(history.length===0) return candidates;
      const disallowedRootsFront=new Set(), disallowedRootsBack=new Set(), disallowedGroups=new Set(), disallowedNums=new Set();
      history.forEach(num=>{
        const str=padNumber(num,digits);
        disallowedNums.add(str);
        if(digits>=2){ disallowedRootsFront.add(digitalRoot(parseInt(str.slice(0,2),10))); disallowedRootsBack.add(digitalRoot(parseInt(str.slice(-2),10))); disallowedGroups.add(group12(parseInt(str.slice(-2),10))); }
      });
      return candidates.filter(num=>{
        const str=padNumber(num,digits);
        if(disallowedNums.has(str)) return false;
        if(digits>=2){
          const front=digitalRoot(parseInt(str.slice(0,2),10));
          const back=digitalRoot(parseInt(str.slice(-2),10));
          if(disallowedRootsFront.has(front)) return false;
          if(disallowedRootsBack.has(back)) return false;
          if(disallowedGroups.has(group12(parseInt(str.slice(-2),10)))) return false;
        }
        return true;
      });
    }

    function showResults(arr){
      const container=document.getElementById('result');
      container.innerHTML='';
      arr.forEach(r=>{const el=document.createElement('div');el.className='chip';el.textContent=r;container.appendChild(el);});
    }

    // Tombol acak biasa (tidak terpengaruh histori)
    document.getElementById('btnNoDup').onclick=()=>{
      const digits=parseInt(document.getElementById('digits').value)||4;
      const count=parseInt(document.getElementById('count').value)||10;
      let candidates=generateAll(digits,false);
      candidates=candidates.slice(0,count);
      showResults(candidates.map(n=>padNumber(n,digits)));
    };
    document.getElementById('btnWithDup').onclick=()=>{
      const digits=parseInt(document.getElementById('digits').value)||4;
      const count=parseInt(document.getElementById('count').value)||10;
      let candidates=generateAll(digits,true);
      candidates=candidates.slice(0,count);
      showResults(candidates.map(n=>padNumber(n,digits)));
    };
    document.getElementById('btnAll').onclick=()=>{
      const digits=parseInt(document.getElementById('digits').value)||4;
      const count=parseInt(document.getElementById('count').value)||10;
      let candidates=generateAll(digits,true);
      candidates=candidates.slice(0,count);
      showResults(candidates.map(n=>padNumber(n,digits)));
    };

    // Tombol Top Prediksi (histori)
    document.getElementById('btnTop').onclick=()=>{
      const history=parseHistory(document.getElementById('history').value);
      const digits=parseInt(document.getElementById('digits').value)||4;
      if(history.length===0){alert("Masukkan histori minimal satu angka."); return;}
      let candidates=generateAll(digits,true);
      candidates=filterByHistory(candidates,history,digits);

      // batas maksimal hasil
      let limit=10;
      if(digits===3) limit=100;
      else if(digits===4) limit=1000;

      // pastikan minimal 5 hasil
      if(candidates.length<5) candidates=shuffle(generateAll(digits,true)).slice(0,Math.min(limit,5));
      else candidates=candidates.slice(0,Math.min(limit,candidates.length));

      showResults(candidates.map(n=>padNumber(n,digits)));
    };
  </script>
</body>
</html>
