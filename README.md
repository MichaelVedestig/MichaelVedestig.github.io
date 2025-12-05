# MichaelVedestig.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kværneriet Solliplass – Allergen + Search Tool</title>
  <style>
    body { font-family: Arial, Helvetica, sans-serif; background:#f9f5f0; color:#333; margin:0; padding:2rem; line-height:1.6; }
    header { text-align:center; background:#2c1a0d; color:#fff; padding:2.5rem; margin-bottom:2rem; border-radius:0 0 12px 12px; }
    h1 { margin:0; font-size:2.8rem; }
    h2 { margin:0.5rem 0 0; font-weight:normal; opacity:0.9; font-size:1.5rem; }

    .container { max-width:1100px; margin:0 auto; background:#fff; border-radius:12px; padding:2rem; box-shadow:0 10px 30px rgba(0,0,0,0.1); }

    .controls { margin-bottom:2rem; text-align:center; }
    .search-box { padding:0.8rem 1.2rem; width:320px; max-width:90%; font-size:1.1rem; border:2px solid #ddd; border-radius:50px; margin:1rem auto; display:block; }
    .search-box:focus { outline:none; border-color:#2c1a0d; }

    .filters { margin:1.5rem 0; padding:1rem; background:#f8f8f8; border-radius:10px; }
    .tag { display:inline-block; background:#e0e0e0; color:#333; padding:0.6rem 1.1rem; margin:0.4rem; border-radius:50px; cursor:pointer; font-size:0.95rem; transition:all 0.2s; }
    .tag:hover { background:#ccc; }
    .tag.active { background:#d32f2f; color:#fff; font-weight:bold; }

    .active-info { margin:1rem 0; font-weight:bold; color:#c62828; text-align:center; }
    .clear-btn { background:#555; color:#fff; border:none; padding:0.6rem 1.2rem; margin-left:1rem; border-radius:50px; cursor:pointer; font-size:0.9rem; }

    .results { display:grid; grid-template-columns:1fr 1fr; gap:2.5rem; margin-top:2rem; }
    .column h3 { padding:0.9rem; margin:0 0 1rem; border-radius:8px; text-align:center; color:#fff; font-size:1.3rem; }
    .safe h3 { background:#2e7d32; }
    .contains h3 { background:#c62828; }

    .dish { background:#fafafa; border:1px solid #eee; border-radius:10px; padding:1.3rem; margin-bottom:1rem; }
    .dish-title { font-size:1.6rem; font-weight:bold; margin:0 0 0.6rem; color:#2c1a0d; }
    .allergens { font-size:0.9rem; margin:0.5rem 0; color:#d32f2f; }
    .component-title { font-weight:bold; margin:1rem 0 0.4rem; color:#555; font-size:1.1rem; }
    .ingredients { margin:0; padding-left:1.5rem; list-style:none; }
    .ingredients li:before { content:"– "; color:#999; }

    .no-results { color:#888; font-style:italic; text-align:center; padding:2.5rem; font-size:1.1rem; }

    .gf-note { color:#2e7d32; font-style:italic; font-size:0.9rem; margin-top:0.5rem; }

    @media (max-width:900px) {
      .results { grid-template-columns:1fr; }
      .search-box { width:95%; }
    }
  </style>
</head>
<body>

<header>
  <h1>Kværneriet Solliplass</h1>
  <h2>Allergen + Search Tool – Staff Only</h2>
</header>

<div class="container">

  <div class="controls">
    <input type="text" id="search" class="search-box" placeholder="Type dish name to search (e.g. Ribbeburger, Wings, Fries)…">
    
    <div class="filters">
      <strong>Select allergens/ingredients (multiple allowed):</strong><br>
      <div class="tag" data-ing="dairy">Dairy</div>
      <div class="tag" data-ing="eggs">Eggs</div>
      <div class="tag" data-ing="gluten">Gluten</div>
      <div class="tag" data-ing="nuts">Nuts</div>
      <div class="tag" data-ing="soy">Soy (contains gluten)</div>
      <div class="tag" data-ing="celery">Celery</div>
      <div class="tag" data-ing="fish">Fish/Anchovy</div>
      <div class="tag" data-ing="onion">Onion</div>
      <div class="tag" data-ing="garlic">Garlic</div>
      <div class="tag" data-ing="mushroom">Mushroom</div>
      <div class="tag" data-ing="tomato">Tomato</div>
      <div class="tag" data-ing="chili">Chili/Spicy</div>
      <div class="tag" data-ing="sesame">Sesame</div>
      <button class="clear-btn" onclick="clearAll()">Clear All</button>
    </div>
  </div>

  <div class="active-info" id="active-info"></div>

  <div class="results">
    <div class="column safe">
      <h3>SAFE – OK for guest</h3>
      <div id="safe-list"><p class="no-results">Start typing or select allergens above</p></div>
    </div>
    <div class="column contains">
      <h3>CONTAINS – Avoid</h3>
      <div id="contains-list"><p class="no-results">Start typing or select allergens above</p></div>
    </div>
  </div>

</div>

<!-- Full menu database -->
<div style="display:none;" id="dish-database">
  <div class="dish-item" data-name="Triple Chili Cheese" data-contains="dairy gluten eggs onion garlic chili">
    <div class="dish-title">Triple Chili Cheese</div>
    <div class="allergens">Dairy, Eggs, Gluten, Onion, Garlic, Chili</div>
    <div class="component-title">Hand-rolled & fried cheese balls</div>
    <ul class="ingredients"><li>Cheese blend</li><li>Triple chili blend</li><li>Double coating</li><li>Frying oil</li></ul>
  </div>

  <div class="dish-item" data-name="Truffled Tater Tots" data-contains="dairy eggs onion garlic">
    <div class="dish-title">Truffled Tater Tots</div>
    <div class="allergens">Dairy, Eggs, Onion, Garlic</div>
    <div class="component-title">Fried potato bites</div>
    <ul class="ingredients"><li>Confit potato cake</li><li>Frying oil</li></ul>
    <div class="component-title">Truffle Peccorino</div>
    <ul class="ingredients"><li>Truffle-infused cheese</li></ul>
    <div class="component-title">Truffle Mayo</div>
    <ul class="ingredients"><li>Mayonnaise base</li><li>Truffle oil or essence</li></ul>
  </div>

  <div class="dish-item" data-name="Corn Ribs" data-contains="dairy eggs onion garlic chili">
    <div class="dish-title">Corn Ribs</div>
    <div class="allergens">Dairy, Eggs, Onion, Garlic, Chili</div>
    <div class="component-title">Fried Corn Ribs</div>
    <ul class="ingredients"><li>Corn on the cob (cut into ribs)</li><li>Mexican dry-rub spices</li><li>Butter</li><li>Frying oil</li></ul>
    <div class="component-title">Feta Cheese</div>
    <ul class="ingredients"><li>Feta cheese crumbles</li></ul>
    <div class="component-title">Aioli</div>
    <ul class="ingredients"><li>Mayonnaise base</li><li>Garlic</li><li>Lemon juice</li><li>Olive oil</li></ul>
  </div>

  <div class="dish-item" data-name="Hot & Spicy Chicken Wings" data-contains="dairy celery chili">
    <div class="dish-title">Hot & Spicy Chicken Wings (6 pcs)</div>
    <div class="allergens">Dairy, Celery, Chili</div>
    <div class="component-title">Chili-Glazed Wings</div>
    <ul class="ingredients"><li>Chicken wings</li><li>Chili glaze sauce</li></ul>
    <div class="component-title">Celery Sticks</div>
    <ul class="ingredients"><li>Fresh celery</li></ul>
    <div class="component-title">Blue Cheese Dip</div>
    <ul class="ingredients"><li>Blue cheese</li><li>Cream</li><li>Sour cream or yogurt</li></ul>
  </div>

  <div class="dish-item" data-name="Original Ribs" data-contains="onion garlic chili">
    <div class="dish-title">Original Ribs (250g)</div>
    <div class="allergens">Onion, Garlic, Chili</div>
    <div class="component-title">Glazed Spare Ribs</div>
    <ul class="ingredients"><li>Pork spare ribs (250g)</li><li>Sweet and savory glaze</li></ul>
  </div>

  <div class="dish-item" data-name="Caesar Salad" data-contains="dairy eggs fish gluten onion garlic">
    <div class="dish-title">Caesar Salad</div>
    <div class="allergens">Dairy, Eggs, Fish, Gluten, Onion, Garlic</div>
    <div class="component-title">Salad Base</div>
    <ul class="ingredients"><li>Romaine lettuce</li><li>Bacon bits</li><li>Semi-dried tomatoes</li><li>Red onion slices</li><li>Croutons</li></ul>
    <div class="component-title">Caesar Dressing</div>
    <ul class="ingredients"><li>Anchovies</li><li>Garlic</li><li>Parmesan cheese</li><li>Lemon juice</li><li>Olive oil</li><li>Egg yolk</li></ul>
    <div class="component-title">Sous-Vide Chicken</div>
    <ul class="ingredients"><li>Chicken breast strips</li><li>Marinade (herbs, oil)</li></ul>
  </div>

  <!-- Burgers with GF alternatives -->
  <div class="dish-item" data-name="Ribbeburger" data-contains="gluten dairy eggs onion garlic" data-gf-alternative="true">
    <div class="dish-title">Ribbeburger</div>
    <div class="allergens">Gluten, Dairy, Eggs, Onion, Garlic</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun</li></ul>
    <div class="component-title">Slow-Roasted Ribbe</div>
    <ul class="ingredients"><li>Pork ribbe (roasted)</li></ul>
    <div class="component-title">Cava-Braised Cabbage</div>
    <ul class="ingredients"><li>Cabbage</li><li>Cava wine</li><li>Onions</li></ul>
    <div class="component-title">Dijon Mustard Mayo</div>
    <ul class="ingredients"><li>Mayonnaise</li><li>Dijon mustard</li></ul>
    <div class="component-title">Crispy Pork Crackling</div>
    <ul class="ingredients"><li>Pork skin (fried)</li></ul>
    <div class="component-title">Apple-Prune Port Compote</div>
    <ul class="ingredients"><li>Apples</li><li>Prunes</li><li>Port wine</li><li>Sugar</li></ul>
  </div>

  <div class="dish-item" data-name="The Boss" data-contains="gluten dairy eggs onion garlic mushroom chili" data-gf-alternative="true">
    <div class="dish-title">The Boss</div>
    <div class="allergens">Gluten, Dairy, Eggs, Onion, Garlic, Mushroom, Chili</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun</li></ul>
    <div class="component-title">Beef Patty</div>
    <ul class="ingredients"><li>Ground beef</li></ul>
    <div class="component-title">Fried Mushrooms and Onions</div>
    <ul class="ingredients"><li>Mushrooms</li><li>Onions</li><li>Frying oil</li></ul>
    <div class="component-title">Honey and Pepper Glazed Bacon</div>
    <ul class="ingredients"><li>Bacon slices</li><li>Honey</li><li>Black pepper</li></ul>
    <div class="component-title">Chipotle Mayo</div>
    <ul class="ingredients"><li>Mayonnaise</li><li>Chipotle peppers</li><li>Adobo sauce</li></ul>
    <div class="component-title">Jarlsberg Cheese</div>
    <ul class="ingredients"><li>Jarlsberg cheese slice</li></ul>
  </div>

  <div class="dish-item" data-name="Umami (Vegetarian)" data-contains="gluten dairy eggs soy onion garlic mushroom tomato chili" data-gf-alternative="true">
    <div class="dish-title">Umami (Vegetarian)</div>
    <div class="allergens">Gluten, Dairy, Eggs, Soy, Onion, Garlic, Mushroom, Tomato, Chili</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun (but soy sauce and chili mayo contain gluten)</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun (or vegetarian alternative)</li></ul>
    <div class="component-title">Vegetarian Patty (Lacto-Ovo)</div>
    <ul class="ingredients"><li>Plant-based patty or egg-based</li></ul>
    <div class="component-title">Parmesan Crisp</div>
    <ul class="ingredients"><li>Parmesan cheese (baked)</li></ul>
    <div class="component-title">Onion Chutney</div>
    <ul class="ingredients"><li>Onions</li><li>Vinegar</li><li>Sugar</li></ul>
    <div class="component-title">Soya-Infused Shiitake Mushrooms</div>
    <ul class="ingredients"><li>Shiitake mushrooms</li><li>Soy sauce</li></ul>
    <div class="component-title">Slow-Baked Tomatoes</div>
    <ul class="ingredients"><li>Tomatoes</li><li>Olive oil</li><li>Herbs</li></ul>
    <div class="component-title">Ketchup and Chili Mayo</div>
    <ul class="ingredients"><li>Ketchup</li><li>Mayonnaise</li><li>Chili</li><li>Soy sauce (in chili mayo)</li></ul>
  </div>

  <div class="dish-item" data-name="Umami (Beef)" data-contains="gluten dairy eggs soy onion garlic mushroom tomato chili" data-gf-alternative="true">
    <div class="dish-title">Umami (Beef)</div>
    <div class="allergens">Gluten, Dairy, Eggs, Soy, Onion, Garlic, Mushroom, Tomato, Chili</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun (but soy sauce and chili mayo contain gluten)</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun (or vegetarian alternative)</li></ul>
    <div class="component-title">Beef Patty</div>
    <ul class="ingredients"><li>Ground beef</li></ul>
    <div class="component-title">Parmesan Crisp</div>
    <ul class="ingredients"><li>Parmesan cheese (baked)</li></ul>
    <div class="component-title">Onion Chutney</div>
    <ul class="ingredients"><li>Onions</li><li>Vinegar</li><li>Sugar</li></ul>
    <div class="component-title">Soya-Infused Shiitake Mushrooms</div>
    <ul class="ingredients"><li>Shiitake mushrooms</li><li>Soy sauce</li></ul>
    <div class="component-title">Slow-Baked Tomatoes</div>
    <ul class="ingredients"><li>Tomatoes</li><li>Olive oil</li><li>Herbs</li></ul>
    <div class="component-title">Ketchup and Chili Mayo</div>
    <ul class="ingredients"><li>Ketchup</li><li>Mayonnaise</li><li>Chili</li><li>Soy sauce (in chili mayo)</li></ul>
  </div>

  <div class="dish-item" data-name="The Big Kahuna" data-contains="gluten dairy eggs onion garlic tomato chili" data-gf-alternative="true">
    <div class="dish-title">The Big Kahuna</div>
    <div class="allergens">Gluten, Dairy, Eggs, Onion, Garlic, Tomato, Chili</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun</li></ul>
    <div class="component-title">Glazed Beef Patty</div>
    <ul class="ingredients"><li>Ground beef</li><li>Glaze sauce</li></ul>
    <div class="component-title">Cheddar Cheese</div>
    <ul class="ingredients"><li>Cheddar slice</li></ul>
    <div class="component-title">Crisp Bacon</div>
    <ul class="ingredients"><li>Bacon slices (fried)</li></ul>
    <div class="component-title">Charred Pineapple Salsa</div>
    <ul class="ingredients"><li>Pineapple (charred)</li><li>Chili for kick</li><li>Onions</li><li>Cilantro</li></ul>
    <div class="component-title">Mâche Salad</div>
    <ul class="ingredients"><li>Mâche leaves</li></ul>
    <div class="component-title">Teriyaki Mayo</div>
    <ul class="ingredients"><li>Mayonnaise</li><li>Teriyaki sauce</li></ul>
  </div>

  <div class="dish-item" data-name="Thai Crispy Chicken" data-contains="gluten dairy eggs onion garlic mushroom chili" data-gf-alternative="true">
    <div class="dish-title">Thai Crispy Chicken</div>
    <div class="allergens">Gluten, Dairy, Eggs, Onion, Garlic, Mushroom, Chili</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun</li></ul>
    <div class="component-title">Cornflake-Encrusted Chicken Patty</div>
    <ul class="ingredients"><li>Chicken breast</li><li>Cornflakes</li><li>Frying oil</li></ul>
    <div class="component-title">Cheddar Cheese</div>
    <ul class="ingredients"><li>Cheddar slice</li></ul>
    <div class="component-title">Tom Yum Mayo</div>
    <ul class="ingredients"><li>Mayonnaise</li><li>Tom Yum paste</li></ul>
    <div class="component-title">Mushrooms</div>
    <ul class="ingredients"><li>Fresh mushrooms</li></ul>
    <div class="component-title">Coriander and Spring Onion</div>
    <ul class="ingredients"><li>Fresh coriander</li><li>Spring onions</li></ul>
  </div>

  <div class="dish-item" data-name="True Blue" data-contains="gluten dairy eggs nuts onion garlic tomato" data-gf-alternative="true">
    <div class="dish-title">True Blue</div>
    <div class="allergens">Gluten, Dairy, Eggs, Nuts, Onion, Garlic, Tomato</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun</li></ul>
    <div class="component-title">Beef Patty</div>
    <ul class="ingredients"><li>Ground beef</li></ul>
    <div class="component-title">Blue Cheese</div>
    <ul class="ingredients"><li>Blue cheese crumbles</li></ul>
    <div class="component-title">Yuzu-Infused Tomato Chutney</div>
    <ul class="ingredients"><li>Tomatoes</li><li>Yuzu juice</li><li>Vinegar</li><li>Sugar</li></ul>
    <div class="component-title">Toasted Pistachios</div>
    <ul class="ingredients"><li>Pistachios</li></ul>
    <div class="component-title">Crispy Fried Kale</div>
    <ul class="ingredients"><li>Kale leaves</li><li>Frying oil</li></ul>
    <div class="component-title">Truffle Mayo</div>
    <ul class="ingredients"><li>Mayonnaise</li><li>Truffle oil</li></ul>
  </div>

  <div class="dish-item" data-name="Burgler" data-contains="gluten dairy eggs onion garlic tomato" data-gf-alternative="true">
    <div class="dish-title">Burgler</div>
    <div class="allergens">Gluten, Dairy, Eggs, Onion, Garlic, Tomato</div>
    <div class="gf-note">GF alternative: Use gluten/dairy/egg-free bun</div>
    <div class="component-title">Bun</div>
    <ul class="ingredients"><li>Brioche bun</li></ul>
    <div class="component-title">Beef Patty</div>
    <ul class="ingredients"><li>Ground beef</li></ul>
    <div class="component-title">Fresh Vegetables</div>
    <ul class="ingredients"><li>Lettuce</li><li>Tomato slices</li><li>Onion rings</li></ul>
    <div class="component-title">Double Cheddar Cheese</div>
    <ul class="ingredients"><li>Cheddar slices (double)</li></ul>
    <div class="component-title">Ketchup</div>
    <ul class="ingredients"><li>Tomato ketchup</li></ul>
    <div class="component-title">Special Dressing</div>
    <ul class="ingredients"><li>Mayonnaise base</li><li>Pickles</li><li>Herbs</li></ul>
  </div>

  <!-- Sides -->
  <div class="dish-item" data-name="Signature Big Cut Fries" data-contains="">
    <div class="dish-title">Signature Big Cut Fries</div>
    <div class="allergens">None</div>
    <div class="component-title">Triple-Cooked Fries</div>
    <ul class="ingredients"><li>Potatoes (hand-cut, thick)</li><li>Vegetable oil</li></ul>
  </div>

  <div class="dish-item" data-name="Green Side Salad" data-contains="dairy eggs onion garlic">
    <div class="dish-title">Green Side Salad</div>
    <div class="allergens">Dairy, Eggs, Onion, Garlic</div>
    <div class="component-title">Salad Greens</div>
    <ul class="ingredients"><li>Mixed greens</li><li>Pickled red onions</li><li>Parmesan shavings</li></ul>
    <div class="component-title">Vinaigrette</div>
    <ul class="ingredients"><li>Olive oil</li><li>Vinegar</li><li>Mustard</li><li>Honey</li></ul>
  </div>

  <div class="dish-item" data-name="Coleslaw" data-contains="dairy eggs">
    <div class="dish-title">Coleslaw</div>
    <div class="allergens">Dairy, Eggs</div>
    <div class="component-title">Creamy Slaw</div>
    <ul class="ingredients"><li>Fresh chopped cabbage</li><li>Onions</li><li>Mayonnaise</li><li>Vinegar</li><li>Sugar</li></ul>
  </div>

  <!-- Desserts -->
  <div class="dish-item" data-name="Soft Serve Deluxe" data-contains="dairy">
    <div class="dish-title">Soft Serve Deluxe</div>
    <div class="allergens">Dairy</div>
    <div class="component-title">Soft Serve Ice Cream</div>
    <ul class="ingredients"><li>Jersey milk</li><li>Cream</li><li>Sugar</li><li>Natural stabilizers</li></ul>
  </div>

  <div class="dish-item" data-name="Chocolate Fondant" data-contains="dairy eggs gluten">
    <div class="dish-title">Chocolate Fondant</div>
    <div class="allergens">Dairy, Eggs, Gluten</div>
    <div class="component-title">Chocolate Cake</div>
    <ul class="ingredients"><li>Dark chocolate</li><li>Butter</li><li>Eggs</li><li>Sugar</li><li>Flour</li></ul>
    <div class="component-title">Liquid Chocolate Center</div>
    <ul class="ingredients"><li>Melted chocolate</li></ul>
    <div class="component-title">Salty Caramel Sauce</div>
    <ul class="ingredients"><li>Sugar</li><li>Cream</li><li>Butter</li><li>Sea salt</li></ul>
    <div class="component-title">White Chocolate Crumble</div>
    <ul class="ingredients"><li>White chocolate</li><li>Flour</li><li>Butter</li></ul>
    <div class="component-title">Orange Marmalade</div>
    <ul class="ingredients"><li>Oranges</li><li>Sugar</li></ul>
    <div class="component-title">Ice Cream</div>
    <ul class="ingredients"><li>Vanilla ice cream base</li></ul>
  </div>
</div>

<script>
  const searchInput = document.getElementById('search');
  const tags = document.querySelectorAll('.tag');
  const safeList = document.getElementById('safe-list');
  const containsList = document.getElementById('contains-list');
  const activeInfo = document.getElementById('active-info');
  const dishDatabase = document.getElementById('dish-database');
  let activeFilters = new Set();

  tags.forEach(tag => {
    tag.addEventListener('click', () => {
      const ing = tag.dataset.ing;
      if (activeFilters.has(ing)) {
        activeFilters.delete(ing);
        tag.classList.remove('active');
      } else {
        activeFilters.add(ing);
        tag.classList.add('active');
      }
      updateInfo();
      filter();
    });
  });

  searchInput.addEventListener('input', filter);

  function updateInfo() {
    if (activeFilters.size === 0 && searchInput.value === '') {
      activeInfo.textContent = '';
      return;
    }
    const filters = activeFilters.size > 0 
      ? 'Filtering: ' + Array.from(activeFilters).map(f => 
          Array.from(tags).find(t => t.dataset.ing === f).textContent
        ).join(' + ')
      : '';
    const search = searchInput.value ? `Search: "${searchInput.value}"` : '';
    activeInfo.textContent = [filters, search].filter(Boolean).join(' • ');
  }

  function clearAll() {
    activeFilters.clear();
    tags.forEach(t => t.classList.remove('active'));
    searchInput.value = '';
    updateInfo();
    filter();
  }

  function filter() {
    safeList.innerHTML = '';
    containsList.innerHTML = '';

    const query = searchInput.value.toLowerCase().trim();

    let safeCount = 0, riskyCount = 0;

    dishDatabase.querySelectorAll('.dish-item').forEach(d => {
      const name = d.dataset.name.toLowerCase();
      if (query && !name.includes(query)) return;

      let containsArr = d.dataset.contains ? d.dataset.contains.split(' ') : [];
      let effectiveContains = [...containsArr];

      // Soy contains gluten
      if (containsArr.includes('soy')) {
        if (!effectiveContains.includes('gluten')) effectiveContains.push('gluten');
      }

      // For GF alternatives (bun swap removes gluten/dairy/eggs if applicable)
      if (d.dataset.gfAlternative === "true") {
        if (activeFilters.has('gluten')) effectiveContains = effectiveContains.filter(x => x !== 'gluten');
        if (activeFilters.has('dairy')) effectiveContains = effectiveContains.filter(x => x !== 'dairy');
        if (activeFilters.has('eggs')) effectiveContains = effectiveContains.filter(x => x !== 'eggs');
      }

      const hasForbidden = Array.from(activeFilters).some(f => effectiveContains.includes(f));

      const clone = d.cloneNode(true);
      clone.className = 'dish';
      clone.style.display = 'block';

      if (hasForbidden) {
        containsList.appendChild(clone);
        riskyCount++;
      } else {
        safeList.appendChild(clone);
        safeCount++;
      }
    });

    if (safeCount === 0) safeList.innerHTML = '<p class="no-results">No safe dishes match your criteria</p>';
    if (riskyCount === 0) containsList.innerHTML = '<p class="no-results">No dishes contain the selected items</p>';

    updateInfo();
  }

  filter();
</script>

</body>
</html>
