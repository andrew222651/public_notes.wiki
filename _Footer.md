<script>
(function(){
  const STRIP_ID = "parade-firstline";
  const FOOTER_SELECTOR = "footer.q-footer .footer.bg-grey-10";

  // Emoji line (two copies for smooth loop)
  const LINE = `
    🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄
    🐞 🐛 🪲 🐜 🐞 🐛 🪲 🐜 🐞 🐛 🪲 🐜
    🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄 🐄
  `;

  function ensureStyles(){
    if(document.getElementById("parade-firstline-style")) return;
    const style = document.createElement("style");
    style.id = "parade-firstline-style";
    style.textContent = `
      #${STRIP_ID}{
        width:100%;
        overflow:hidden;
        background:#1f1f1f;
        border-bottom:1px solid rgba(255,255,255,.12);
        padding:8px 0;
      }
      #${STRIP_ID} .marquee{
        display:flex;
        width:max-content;
        gap:56px;
        will-change: transform;
        animation: paradeMove 22s linear infinite;
      }
      #${STRIP_ID} .line{
        white-space:nowrap;
        font-size:18px;
        letter-spacing:3px;
        line-height:1;
        filter: drop-shadow(0 2px 4px rgba(0,0,0,.4));
      }
      @keyframes paradeMove{
        from { transform: translateX(0); }
        to   { transform: translateX(-50%); }
      }
    `;
    document.head.appendChild(style);
  }

  function buildStrip(){
    let strip = document.getElementById(STRIP_ID);
    if(strip) return strip;

    strip = document.createElement("div");
    strip.id = STRIP_ID;
    strip.setAttribute("aria-hidden", "true");

    strip.innerHTML = `
      <div class="marquee">
        <span class="line">${LINE}</span>
        <span class="line" aria-hidden="true">${LINE}</span>
      </div>
    `;
    return strip;
  }

  function removeDuplicates(){
    const all = document.querySelectorAll("#" + STRIP_ID);
    if(all.length <= 1) return;
    // keep the first, remove the rest
    for(let i=1;i<all.length;i++) all[i].remove();
  }

  function pinToTop(){
    const footerBlock = document.querySelector(FOOTER_SELECTOR);
    if(!footerBlock) return false;

    ensureStyles();
    removeDuplicates();

    const strip = buildStrip();

    // If Vue moved it elsewhere, re-prepend it
    if(footerBlock.firstElementChild !== strip){
      footerBlock.insertBefore(strip, footerBlock.firstElementChild);
    }
    return true;
  }

  function startObserver(){
    const footerBlock = document.querySelector(FOOTER_SELECTOR);
    if(!footerBlock) return;

    // Observe changes inside footerBlock; if Vue rearranges, put it back on top
    const obs = new MutationObserver(() => {
      pinToTop();
    });

    obs.observe(footerBlock, { childList: true, subtree: false });
  }

  function boot(){
    // Try repeatedly because Quasar/Vue can mount later
    let tries = 0;
    const t = setInterval(() => {
      tries++;
      const ok = pinToTop();
      if(ok){
        clearInterval(t);
        startObserver();
      }
      if(tries > 25) clearInterval(t); // ~5s max
    }, 200);
  }

  if(document.readyState === "loading"){
    document.addEventListener("DOMContentLoaded", boot);
  } else {
    boot();
  }
})();
</script>