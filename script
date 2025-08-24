const taskInput = document.getElementById('task-input');
const addBtn = document.getElementById('add-btn');
const taskList = document.getElementById('task-list');
const filters = document.querySelectorAll('.filter');

const bgButton = document.getElementById('change-bg');
const themeToggle = document.getElementById('toggle-theme');

const bgImages = [
  'BGs/bg1.png',
  'BGs/bg2.jpg',
  'BGs/bg3.jpg',
  'BGs/bg4.jpg',
  'BGs/bg4.jpg',
  'BGs/bg5.jpg',
  'BGs/bg6.png',
  'BGs/bg7.jpg',

];

let currentBgIndex = 0;

bgButton.addEventListener('click', () => {
  currentBgIndex = (currentBgIndex + 1) % bgImages.length;
  document.body.style.backgroundImage = `url('${bgImages[currentBgIndex]}')`;
});

let tasks = JSON.parse(localStorage.getItem('tasks')) || [];
let currentFilter = 'all';

function saveTasks() {
  localStorage.setItem('tasks', JSON.stringify(tasks));
}

function renderTasks() {
  taskList.innerHTML = '';
  const filteredTasks = tasks.filter(task => {
    if (currentFilter === 'active') return !task.completed;
    if (currentFilter === 'completed') return task.completed;
    return true;
  });

  filteredTasks.forEach((task, index) => {
    const li = document.createElement('li');
    li.className = 'task-item' + (task.completed ? ' completed' : '');

    li.innerHTML = `
      <input type="checkbox" ${task.completed ? 'checked' : ''} data-index="${index}">
      <span class="task-text" contenteditable="false">${task.text}</span>
      <button data-action="edit" data-index="${index}">Edit ✏️</button>
      <button data-action="delete" data-index="${index}">Delete 🗑️</button>
    `;

    taskList.appendChild(li);
  });
}

addBtn.addEventListener('click', () => {
  const text = taskInput.value.trim();
  if (text) {
    tasks.push({ text, completed: false });
    taskInput.value = '';
    saveTasks();
    renderTasks();
  }
});

taskList.addEventListener('click', e => {
  const index = e.target.dataset.index;
  if (e.target.matches('input[type="checkbox"]')) {
    tasks[index].completed = !tasks[index].completed;
    saveTasks();
    renderTasks();
  } else if (e.target.dataset.action === 'delete') {
    tasks.splice(index, 1);
    saveTasks();
    renderTasks();
  } else if (e.target.dataset.action === 'edit') {
    const span = e.target.parentElement.querySelector('.task-text');
    span.contentEditable = true;
    span.focus();

    span.addEventListener('blur', () => {
      tasks[index].text = span.innerText.trim();
      span.contentEditable = false;
      saveTasks();
      renderTasks();
    }, { once: true });
  }
});

filters.forEach(btn =>
  btn.addEventListener('click', () => {
    filters.forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    currentFilter = btn.dataset.filter;
    renderTasks();
  })
);

themeToggle.addEventListener('click', () => {
  const isDark = document.body.classList.toggle('dark');

  // Remove background image on toggle
  document.body.style.backgroundImage = 'none';

  // Update toggle icon
  themeToggle.textContent = isDark ? '☀️' : '🌙';
});

// Initial render
renderTasks();
