import React, { useState, useEffect } from 'react';
import { 
  CheckCircle2, 
  Circle, 
  Plus, 
  Trash2, 
  Timer, 
  ListTodo, 
  Settings, 
  X,
  Play,
  Pause,
  RotateCcw,
  Share
} from 'lucide-react';

// --- Components ---

const Navigation = ({ activeTab, setActiveTab }) => {
  return (
    <div className="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 px-6 py-3 flex justify-between items-center z-50 pb-safe">
      <button 
        onClick={() => setActiveTab('tasks')}
        className={`flex flex-col items-center space-y-1 ${activeTab === 'tasks' ? 'text-blue-600' : 'text-gray-400'}`}
      >
        <ListTodo size={24} />
        <span className="text-xs font-medium">အလုပ်များ</span>
      </button>
      
      <button 
        onClick={() => setActiveTab('timer')}
        className={`flex flex-col items-center space-y-1 ${activeTab === 'timer' ? 'text-blue-600' : 'text-gray-400'}`}
      >
        <Timer size={24} />
        <span className="text-xs font-medium">အာရုံစိုက်ရန်</span>
      </button>

      <button 
        onClick={() => setActiveTab('settings')}
        className={`flex flex-col items-center space-y-1 ${activeTab === 'settings' ? 'text-blue-600' : 'text-gray-400'}`}
      >
        <Settings size={24} />
        <span className="text-xs font-medium">ထည့်သွင်းရန်</span>
      </button>
    </div>
  );
};

const Header = ({ title }) => (
  <div className="bg-white/90 backdrop-blur-md sticky top-0 z-40 px-6 py-4 border-b border-gray-100 shadow-sm text-center">
    <h1 className="text-xl font-bold text-gray-800">{title}</h1>
  </div>
);

// --- Task View ---

const TaskView = ({ tasks, toggleTask, deleteTask, addTask }) => {
  const [input, setInput] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!input.trim()) return;
    addTask(input);
    setInput('');
  };

  return (
    <div className="pb-24">
      <Header title="ကျွန်ုပ်၏ အလုပ်များ" />
      
      <div className="p-4 space-y-3">
        {tasks.length === 0 && (
          <div className="text-center py-20 text-gray-400">
            <div className="flex justify-center mb-4">
              <ListTodo size={48} className="opacity-20" />
            </div>
            <p>အလုပ်သစ်များ ထည့်သွင်းပါ</p>
          </div>
        )}

        {tasks.map(task => (
          <div 
            key={task.id} 
            className={`flex items-center justify-between p-4 rounded-xl shadow-sm border transition-all ${
              task.completed ? 'bg-gray-50 border-gray-100' : 'bg-white border-gray-100'
            }`}
          >
            <div className="flex items-center gap-3 flex-1 overflow-hidden">
              <button 
                onClick={() => toggleTask(task.id)}
                className={`flex-shrink-0 transition-colors ${task.completed ? 'text-green-500' : 'text-gray-300 hover:text-blue-500'}`}
              >
                {task.completed ? <CheckCircle2 size={24} /> : <Circle size={24} />}
              </button>
              <span className={`truncate text-base ${task.completed ? 'text-gray-400 line-through' : 'text-gray-700'}`}>
                {task.text}
              </span>
            </div>
            <button 
              onClick={() => deleteTask(task.id)}
              className="text-gray-300 hover:text-red-400 p-2 -mr-2"
            >
              <Trash2 size={18} />
            </button>
          </div>
        ))}
      </div>

      <div className="fixed bottom-20 left-0 right-0 p-4 bg-gradient-to-t from-white via-white to-transparent">
        <form onSubmit={handleSubmit} className="flex gap-2 shadow-lg rounded-full bg-white p-2 border border-gray-100">
          <input
            type="text"
            value={input}
            onChange={(e) => setInput(e.target.value)}
            placeholder="အလုပ်အသစ် ရေးရန်..."
            className="flex-1 px-4 py-2 bg-transparent outline-none text-gray-700"
          />
          <button 
            type="submit"
            className="bg-blue-600 text-white p-3 rounded-full hover:bg-blue-700 transition-colors shadow-md"
          >
            <Plus size={20} />
          </button>
        </form>
      </div>
    </div>
  );
};

// --- Timer View ---

const TimerView = () => {
  const [timeLeft, setTimeLeft] = useState(25 * 60);
  const [isActive, setIsActive] = useState(false);
  const [mode, setMode] = useState('focus');

  useEffect(() => {
    let interval = null;
    if (isActive && timeLeft > 0) {
      interval = setInterval(() => {
        setTimeLeft(timeLeft - 1);
      }, 1000);
    } else if (timeLeft === 0) {
      setIsActive(false);
    }
    return () => clearInterval(interval);
  }, [isActive, timeLeft]);

  const toggleTimer = () => setIsActive(!isActive);
  
  const resetTimer = () => {
    setIsActive(false);
    setTimeLeft(mode === 'focus' ? 25 * 60 : 5 * 60);
  };

  const setTimerMode = (newMode) => {
    setMode(newMode);
    setIsActive(false);
    setTimeLeft(newMode === 'focus' ? 25 * 60 : 5 * 60);
  };

  const formatTime = (seconds) => {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
  };

  const progress = mode === 'focus' 
    ? ((25 * 60 - timeLeft) / (25 * 60)) * 100 
    : ((5 * 60 - timeLeft) / (5 * 60)) * 100;

  return (
    <div className="h-full flex flex-col items-center relative overflow-hidden bg-slate-50 min-h-screen">
      <Header title="အချိန်တိုင်းစက်" />
      
      <div className="flex-1 flex flex-col items-center justify-center w-full px-6 -mt-20">
        <div className="flex bg-gray-200 p-1 rounded-full mb-8">
          <button
            onClick={() => setTimerMode('focus')}
            className={`px-6 py-2 rounded-full text-sm font-medium transition-all ${
              mode === 'focus' ? 'bg-white text-blue-600 shadow-sm' : 'text-gray-500'
            }`}
          >
            အာရုံစိုက်
          </button>
          <button
            onClick={() => setTimerMode('break')}
            className={`px-6 py-2 rounded-full text-sm font-medium transition-all ${
              mode === 'break' ? 'bg-white text-green-600 shadow-sm' : 'text-gray-500'
            }`}
          >
            အနားယူ
          </button>
        </div>

        <div className="relative w-64 h-64 flex items-center justify-center mb-10">
          <svg className="absolute w-full h-full transform -rotate-90">
            <circle cx="128" cy="128" r="120" stroke="currentColor" strokeWidth="12" fill="transparent" className="text-gray-200" />
            <circle
              cx="128" cy="128" r="120" stroke="currentColor" strokeWidth="12" fill="transparent"
              strokeDasharray={2 * Math.PI * 120}
              strokeDashoffset={2 * Math.PI * 120 * (1 - progress / 100)}
              className={`transition-all duration-1000 ${mode === 'focus' ? 'text-blue-500' : 'text-green-500'}`}
              strokeLinecap="round"
            />
          </svg>
          <div className="text-6xl font-mono font-bold text-gray-800 z-10">{formatTime(timeLeft)}</div>
        </div>

        <div className="flex items-center gap-6">
          <button 
            onClick={toggleTimer}
            className={`p-6 rounded-full shadow-lg transition-transform active:scale-95 text-white ${
              mode === 'focus' ? 'bg-blue-600 hover:bg-blue-700' : 'bg-green-600 hover:bg-green-700'
            }`}
          >
            {isActive ? <Pause size={32} fill="currentColor" /> : <Play size={32} fill="currentColor" className="ml-1" />}
          </button>
          
          <button 
            onClick={resetTimer}
            className="p-4 rounded-full bg-white border border-gray-200 text-gray-500 hover:bg-gray-50 shadow-sm transition-transform active:scale-95"
          >
            <RotateCcw size={24} />
          </button>
        </div>
      </div>
    </div>
  );
};

// --- Install Guide View ---

const SettingsView = () => (
  <div className="bg-slate-50 min-h-screen pb-24">
    <Header title="ဖုန်းထဲသို့ ထည့်သွင်းနည်း" />
    
    <div className="p-6 space-y-6">
      <div className="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
        <div className="flex items-center gap-3 mb-4 text-blue-600">
          <Share size={24} />
          <h2 className="text-lg font-bold">iOS (iPhone/iPad)</h2>
        </div>
        <ol className="list-decimal list-inside space-y-3 text-gray-600 text-sm leading-relaxed">
          <li>ဤစာမျက်နှာကို <strong>Safari</strong> တွင်ဖွင့်ပါ။</li>
          <li>မျက်နှာပြင်အောက်ခြေရှိ <strong>Share</strong> ခလုတ်ကို နှိပ်ပါ။</li>
          <li>အောက်သို့ဆင်းပြီး <strong>Add to Home Screen</strong> ကို နှိပ်ပါ။</li>
          <li>ညာဘက်အပေါ်ထောင့်ရှိ <strong>Add</strong> ကို နှိပ်ပါ။</li>
        </ol>
      </div>

      <div className="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
        <div className="flex items-center gap-3 mb-4 text-green-600">
          <Settings size={24} />
          <h2 className="text-lg font-bold">Android (Chrome)</h2>
        </div>
        <ol className="list-decimal list-inside space-y-3 text-gray-600 text-sm leading-relaxed">
          <li>ဤစာမျက်နှာကို <strong>Chrome</strong> တွင်ဖွင့်ပါ။</li>
          <li>ညာဘက်အပေါ်ထောင့်ရှိ <strong>အစက်သုံးစက်</strong> ကို နှိပ်ပါ။</li>
          <li><strong>Add to Home Screen</strong> သို့မဟုတ် <strong>Install App</strong> ကို နှိပ်ပါ။</li>
        </ol>
      </div>
    </div>
  </div>
);

export default function App() {
  const [activeTab, setActiveTab] = useState('tasks');
  const [tasks, setTasks] = useState([
    { id: 1, text: 'အပလီကေးရှင်းမှ ကြိုဆိုပါတယ်!', completed: false },
    { id: 2, text: 'အချိန်တိုင်းစက်ကို စမ်းသပ်ကြည့်ပါ', completed: false },
    { id: 3, text: 'ဖုန်း၏ Home Screen တွင် ထည့်သွင်းပါ', completed: true },
  ]);

  const addTask = (text) => {
    const newTask = { id: Date.now(), text, completed: false };
    setTasks([newTask, ...tasks]);
  };

  const toggleTask = (id) => {
    setTasks(tasks.map(task => task.id === id ? { ...task, completed: !task.completed } : task));
  };

  const deleteTask = (id) => {
    setTasks(tasks.filter(task => task.id !== id));
  };

  return (
    <div className="font-sans text-gray-900 bg-slate-50 min-h-screen select-none">
      <main className="max-w-md mx-auto bg-white min-h-screen shadow-2xl overflow-hidden relative">
        {activeTab === 'tasks' && <TaskView tasks={tasks} toggleTask={toggleTask} deleteTask={deleteTask} addTask={addTask} />}
        {activeTab === 'timer' && <TimerView />}
        {activeTab === 'settings' && <SettingsView />}
        <Navigation activeTab={activeTab} setActiveTab={setActiveTab} />
      </main>
    </div>
  );
}

