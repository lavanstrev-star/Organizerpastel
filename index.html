<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pastel Rainbow Daily Organizer</title>
<style>
  :root {
    --bg: #181820;
    --card: #242430;
    --text: #f4f4f8;
    --subtext: #a6a6b8;
    --border: #363646;
    --input-bg: #2e2e3d;
    --red: #ffb3ba;
    --orange: #ffdfba;
    --yellow: #ffffba;
    --green: #baffc9;
    --blue: #bae1ff;
    --purple: #e0bbe4;
    --pink: #ffc8dd;
    --dark-text: #1e1e26;
  }

  body.light-mode {
    --bg: #faf9fc;
    --card: #ffffff;
    --text: #22222b;
    --subtext: #68687a;
    --border: #e4e4ec;
    --input-bg: #f1f0f7;
  }

  * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }
  body {
    margin: 0;
    padding: 20px;
    background-color: var(--bg);
    color: var(--text);
    font-size: 18px;
    transition: background 0.3s, color 0.3s;
  }

  .container { max-width: 900px; margin: 0 auto; }

  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-bottom: 24px;
  }

  h1 {
    margin: 0;
    font-size: 1.8rem;
    background: linear-gradient(90deg, var(--red), var(--orange), var(--yellow), var(--green), var(--blue), var(--purple));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  button {
    border: none;
    border-radius: 12px;
    padding: 10px 18px;
    font-size: 1rem;
    font-weight: 600;
    color: var(--dark-text);
    cursor: pointer;
    transition: transform 0.15s, opacity 0.15s;
  }
  button:hover { transform: translateY(-2px); opacity: 0.92; }
  button:active { transform: scale(0.97); }

  .tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 24px;
  }

  .tab-btn { opacity: 0.7; }
  .tab-btn.active { opacity: 1; box-shadow: 0 4px 12px rgba(0,0,0,0.25); outline: 3px solid var(--text); }
  .tab-btn[data-color="red"] { background: var(--red); }
  .tab-btn[data-color="orange"] { background: var(--orange); }
  .tab-btn[data-color="yellow"] { background: var(--yellow); }
  .tab-btn[data-color="green"] { background: var(--green); }
  .tab-btn[data-color="blue"] { background: var(--blue); }

  .panel { display: none; background: var(--card); padding: 24px; border-radius: 18px; border: 1px solid var(--border); }
  .panel.active { display: block; }

  .row { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 18px; }
  input, select, textarea {
    background: var(--input-bg);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 12px 14px;
    font-size: 1rem;
  }
  input[type="text"] { flex: 1; min-width: 200px; }

  .task-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--input-bg);
    padding: 14px;
    border-radius: 12px;
    margin-bottom: 10px;
    gap: 12px;
  }
  .task-item.done span.task-text { text-decoration: line-through; opacity: 0.55; }
  .badge {
    padding: 4px 10px;
    border-radius: 8px;
    font-size: 0.85rem;
    font-weight: 700;
    color: var(--dark-text);
  }
  .badge-Work { background: var(--blue); }
  .badge-Personal { background: var(--pink); }
  .badge-Errands { background: var(--yellow); }

  .matrix-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 16px;
  }
  .quadrant {
    padding: 16px;
    border-radius: 14px;
    color: var(--dark-text);
    min-height: 160px;
  }
  .quadrant h3 { margin-top: 0; }
  .quadrant ul { padding-left: 20px; margin: 0; }

  .water-glasses { display: flex; flex-wrap: wrap; gap: 12px; margin: 16px 0; }
  .glass {
    width: 52px;
    height: 68px;
    border-radius: 8px 8px 16px 16px;
    border: 3px solid var(--blue);
    background: transparent;
    cursor: pointer;
    transition: background 0.25s, transform 0.2s;
  }
  .glass.filled { background: var(--blue); transform: scale(1.05); }

  .mood-options { display: flex; gap: 14px; flex-wrap: wrap; margin: 16px 0; }
  .mood-btn { font-size: 1.5rem; padding: 12px 18px; background: var(--input-bg); color: var(--text); }
  .mood-btn.selected { outline: 3px solid var(--purple); background: var(--purple); color: var(--dark-text); }

  .meal-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; }
  .meal-card { background: var(--input-bg); padding: 16px; border-radius: 14px; }
  .meal-card textarea { width: 100%; height: 90px; resize: vertical; margin-top: 8px; }

  .habit-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--input-bg);
    padding: 14px;
    border-radius: 12px;
    margin-bottom: 10px;
  }

  .confetti {
    position: fixed;
    width: 10px;
    height: 10px;
    border-radius: 50%;
    pointer-events: none;
    animation: pop 0.85s ease-out forwards;
    z-index: 9999;
  }
  @keyframes pop {
    0% { transform: translate(0, 0) scale(1); opacity: 1; }
    100% { transform: translate(var(--dx), var(--dy)) scale(0.3); opacity: 0; }
  }
</style>
</head>
<body>

<div class="container">
  <header>
    <h1>✨ Pastel Daily Organizer</h1>
    <button id="themeToggle" style="background: var(--purple);">☀️ Light Mode</button>
  </header>

  <nav class="tabs">
    <button class="tab-btn active" data-tab="tasks" data-color="red">✅ Tasks</button>
    <button class="tab-btn" data-tab="matrix" data-color="orange">🎯 Priority Matrix</button>
    <button class="tab-btn" data-tab="wellness" data-color="yellow">💧 Water & Mood</button>
    <button class="tab-btn" data-tab="meals" data-color="green">🥗 Meal Planner</button>
    <button class="tab-btn" data-tab="habits" data-color="blue">🔥 Habit Streaks</button>
  </nav>

  <!-- TASKS PANEL -->
  <section id="tasks" class="panel active">
    <h2>Daily Tasks</h2>
    <div class="row">
      <input type="text" id="taskInput" placeholder="Add a new task...">
      <select id="taskCategory">
        <option value="Work">Work</option>
        <option value="Personal">Personal</option>
        <option value="Errands">Errands</option>
      </select>
      <select id="taskQuadrant">
        <option value="q1">Do First (Urgent & Important)</option>
        <option value="q2">Schedule (Important)</option>
        <option value="q3">Delegate (Urgent)</option>
        <option value="q4">Eliminate / Later</option>
      </select>
      <button id="addTaskBtn" style="background: var(--green);">+ Add Task</button>
    </div>
    <div id="taskList"></div>
  </section>

  <!-- PRIORITY MATRIX PANEL -->
  <section id="matrix" class="panel">
    <h2>Priority Matrix</h2>
    <p style="color: var(--subtext);">Automatically synced with your tasks.</p>
    <div class="matrix-grid">
      <div class="quadrant" style="background: var(--red);">
        <h3>🔥 Do First</h3>
        <ul id="q1List"></ul>
      </div>
      <div class="quadrant" style="background: var(--blue);">
        <h3>📅 Schedule</h3>
        <ul id="q2List"></ul>
      </div>
      <div class="quadrant" style="background: var(--yellow);">
        <h3>🤝 Delegate</h3>
        <ul id="q3List"></ul>
      </div>
      <div class="quadrant" style="background: var(--green);">
        <h3>🌿 Later</h3>
        <ul id="q4List"></ul>
      </div>
    </div>
  </section>

  <!-- WATER & MOOD PANEL -->
  <section id="wellness" class="panel">
    <h2>💧 Water Intake (Goal: 8 Glasses)</h2>
    <p id="waterStatus">0 / 8 glasses completed</p>
    <div class="water-glasses" id="waterGlasses"></div>
    <button id="resetWaterBtn" style="background: var(--orange); margin-bottom: 28px;">Reset Water</button>

    <h2>🌈 Today's Mood</h2>
    <div class="mood-options" id="moodOptions">
      <button class="mood-btn" data-mood="😄 Energized">😄 Energized</button>
      <button class="mood-btn" data-mood="🙂 Calm">🙂 Calm</button>
      <button class="mood-btn" data-mood="😐 Neutral">😐 Neutral</button>
      <button class="mood-btn" data-mood="😴 Tired">😴 Tired</button>
      <button class="mood-btn" data-mood="😣 Stressed">😣 Stressed</button>
    </div>
    <p id="moodDisplay" style="color: var(--subtext);">No mood logged yet today.</p>
  </section>

  <!-- MEAL PLANNER PANEL -->
  <section id="meals" class="panel">
    <h2>🥗 Daily Meal Planner</h2>
    <div class="meal-grid">
      <div class="meal-card">
        <strong style="color: var(--orange);">🥞 Breakfast</strong>
        <textarea id="mealBreakfast" placeholder="Oatmeal, berries, coffee..."></textarea>
      </div>
      <div class="meal-card">
        <strong style="color: var(--green);">🥙 Lunch</strong>
        <textarea id="mealLunch" placeholder="Chicken salad, wrap..."></textarea>
      </div>
      <div class="meal-card">
        <strong style="color: var(--blue);">🍝 Dinner</strong>
        <textarea id="mealDinner" placeholder="Grilled salmon, veggies..."></textarea>
      </div>
      <div class="meal-card">
        <strong style="color: var(--pink);">🍎 Snacks</strong>
        <textarea id="mealSnacks" placeholder="Almonds, yogurt, fruit..."></textarea>
      </div>
    </div>
  </section>

  <!-- HABIT STREAKS PANEL -->
  <section id="habits" class="panel">
    <h2>🔥 Habit Streak Counter</h2>
    <div class="row">
      <input type="text" id="habitInput" placeholder="New habit (e.g., Read 20 mins)...">
      <button id="addHabitBtn" style="background: var(--purple);">+ Add Habit</button>
    </div>
    <div id="habitList"></div>
  </section>
</div>

<script>
  let state = JSON.parse(localStorage.getItem('pastelOrganizer')) || {
    lightMode: false,
    tasks: [
      { id: 1, text: 'Review morning emails', category: 'Work', quadrant: 'q1', done: false },
      { id: 2, text: 'Pick up groceries', category: 'Errands', quadrant: 'q2', done: false }
    ],
    water: 0,
    mood: '',
    meals: { breakfast: '', lunch: '', dinner: '', snacks: '' },
    habits: [
      { id: 1, name: 'Morning Stretch', streak: 3, doneToday: false },
      { id: 2, name: 'No Late-Night Screens', streak: 5, doneToday: false }
    ]
  };

  function save() {
    localStorage.setItem('pastelOrganizer', JSON.stringify(state));
  }

  function celebrate(x, y) {
    const colors = ['#ffb3ba', '#ffdfba', '#ffffba', '#baffc9', '#bae1ff', '#e0bbe4'];
    for (let i = 0; i < 24; i++) {
      const dot = document.createElement('div');
      dot.className = 'confetti';
      dot.style.left = x + 'px';
      dot.style.top = y + 'px';
      dot.style.backgroundColor = colors[i % colors.length];
      const angle = (Math.PI * 2 * i) / 24;
      const dist = 40 + Math.random() * 70;
      dot.style.setProperty('--dx', Math.cos(angle) * dist + 'px');
      dot.style.setProperty('--dy', Math.sin(angle) * dist + 'px');
      document.body.appendChild(dot);
      setTimeout(() => dot.remove(), 900);
    }
  }

  const themeBtn = document.getElementById('themeToggle');
  function applyTheme() {
    document.body.classList.toggle('light-mode', state.lightMode);
    themeBtn.textContent = state.lightMode ? '🌙 Dark Mode' : '☀️ Light Mode';
  }
  themeBtn.onclick = () => {
    state.lightMode = !state.lightMode;
    applyTheme();
    save();
  };

  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.onclick = () => {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
      btn.classList.add('active');
      document.getElementById(btn.dataset.tab).classList.add('active');
    };
  });

  function renderTasks() {
    const list = document.getElementById('taskList');
    const quads = {
      q1: document.getElementById('q1List'),
      q2: document.getElementById('q2List'),
      q3: document.getElementById('q3List'),
      q4: document.getElementById('q4List')
    };
    list.innerHTML = '';
    Object.values(quads).forEach(ul => ul.innerHTML = '');

    state.tasks.forEach(task => {
      const div = document.createElement('div');
      div.className = 'task-item' + (task.done ? ' done' : '');
      div.innerHTML = `
        <div style="display:flex; align-items:center; gap:12px;">
          <input type="checkbox" ${task.done ? 'checked' : ''} style="width:22px; height:22px; cursor:pointer;">
          <span class="task-text">${task.text}</span>
          <span class="badge badge-${task.category}">${task.category}</span>
        </div>
        <button style="background: var(--red); padding: 6px 12px;">✕</button>
      `;

      const checkbox = div.querySelector('input');
      checkbox.onchange = () => {
        task.done = checkbox.checked;
        if (task.done) {
          const rect = checkbox.getBoundingClientRect();
          celebrate(rect.left + 10, rect.top + 10);
        }
        save();
        renderTasks();
      };

      div.querySelector('button').onclick = () => {
        state.tasks = state.tasks.filter(t => t.id !== task.id);
        save();
        renderTasks();
      };

      list.appendChild(div);

      const li = document.createElement('li');
      li.textContent = task.text + (task.done ? ' ✓' : '');
      quads[task.quadrant].appendChild(li);
    });
  }

  document.getElementById('addTaskBtn').onclick = () => {
    const input = document.getElementById('taskInput');
    if (!input.value.trim()) return;
    state.tasks.push({
      id: Date.now(),
      text: input.value.trim(),
      category: document.getElementById('taskCategory').value,
      quadrant: document.getElementById('taskQuadrant').value,
      done: false
    });
    input.value = '';
    save();
    renderTasks();
  };

  function renderWater() {
    const container = document.getElementById('waterGlasses');
    container.innerHTML = '';
    for (let i = 1; i <= 8; i++) {
      const glass = document.createElement('div');
      glass.className = 'glass' + (i <= state.water ? ' filled' : '');
      glass.onclick = (e) => {
        state.water = i;
        if (i === 8) celebrate(e.clientX, e.clientY);
        save();
        renderWater();
      };
      container.appendChild(glass);
    }
    document.getElementById('waterStatus').textContent = `${state.water} / 8 glasses completed` + (state.water === 8 ? ' 🎉 Goal Reached!' : '');
  }

  document.getElementById('resetWaterBtn').onclick = () => {
    state.water = 0;
    save();
    renderWater();
  };

  function renderMood() {
    document.querySelectorAll('.mood-btn').forEach(btn => {
      btn.classList.toggle('selected', btn.dataset.mood === state.mood);
      btn.onclick = () => {
        state.mood = btn.dataset.mood;
        save();
        renderMood();
      };
    });
    document.getElementById('moodDisplay').textContent = state.mood ? `Current Mood: ${state.mood}` : 'No mood logged yet today.';
  }

  ['Breakfast', 'Lunch', 'Dinner', 'Snacks'].forEach(meal => {
    const key = meal.toLowerCase();
    const el = document.getElementById('meal' + meal);
    el.value = state.meals[key] || '';
    el.oninput = () => {
      state.meals[key] = el.value;
      save();
    };
  });

  function renderHabits() {
    const list = document.getElementById('habitList');
    list.innerHTML = '';
    state.habits.forEach(habit => {
      const row = document.createElement('div');
      row.className = 'habit-row';
      row.innerHTML = `
        <div>
          <strong>${habit.name}</strong>
          <div style="color: var(--orange); font-size: 0.95rem;">🔥 ${habit.streak} day streak</div>
        </div>
        <div style="display:flex; gap:10px;">
          <button style="background: ${habit.doneToday ? 'var(--green)' : 'var(--blue)'};">
            ${habit.doneToday ? '✓ Done Today' : 'Check In'}
          </button>
          <button style="background: var(--red); padding: 8px 12px;">✕</button>
        </div>
      `;
      const buttons = row.querySelectorAll('button');
      buttons[0].onclick = (e) => {
        if (!habit.doneToday) {
          habit.doneToday = true;
          habit.streak += 1;
          celebrate(e.clientX, e.clientY);
        } else {
          habit.doneToday = false;
          habit.streak = Math.max(0, habit.streak - 1);
        }
        save();
        renderHabits();
      };
      buttons[1].onclick = () => {
        state.habits = state.habits.filter(h => h.id !== habit.id);
        save();
        renderHabits();
      };
      list.appendChild(row);
    });
  }

  document.getElementById('addHabitBtn').onclick = () => {
    const input = document.getElementById('habitInput');
    if (!input.value.trim()) return;
    state.habits.push({ id: Date.now(), name: input.value.trim(), streak: 0, doneToday: false });
    input.value = '';
    save();
    renderHabits();
  };

  applyTheme();
  renderTasks();
  renderWater();
  renderMood();
  renderHabits();
</script>
</body>
</html>
