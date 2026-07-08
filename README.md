# SINEW
  bag: `<svg viewBox="0 0 40 40"><rect x="6" y="14" width="28" height="20" rx="2"/><path d="M14 14 V10 C14 7 16 5 20 5 C24 5 26 7 26 10 V14"/><circle cx="20" cy="24" r="3"/></svg>`,
  posture: `<svg viewBox="0 0 40 40"><path d="M12 8 C12 8 10 20 12 26 M28 8 C28 8 30 20 28 26"/><path d="M12 8 H28 M12 26 C12 30 16 34 20 34 C24 34 28 30 28 26"/></svg>`,
  ring: `<svg viewBox="0 0 40 40"><circle cx="20" cy="20" r="12"/><circle cx="20" cy="20" r="6"/></svg>`
};

function money(n){ return "$" + n.toFixed(2); }

function render(){
  const list = document.getElementById("product-list");
  list.innerHTML = PRODUCTS.map(p => `
    <div class="card">
      <div class="icon">${ICONS[p.icon]}</div>
      <div class="card-body">
        <h3>${p.name}</h3>
        <div class="tag">${p.tag}</div>
      </div>
      <div class="card-foot">
        <div class="price"><span class="was">${money(p.was)}</span>${money(p.price)}</div>
        <a class="buy-btn" href="${p.stripeLink}" target="_blank" rel="noopener">Buy now</a>
      </div>
    </div>
  `).join("");
}
render();
</script>

</body>
</html>