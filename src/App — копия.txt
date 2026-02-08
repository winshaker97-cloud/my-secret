import React, { useState, useMemo } from 'react';
import { Moon, Sun, Plus, Users, Skull, X, Trash2, Edit3, Beer } from 'lucide-react';
// --- РАСКОММЕНТИРУЙТЕ СВОЙ ИМПОРТ И УДАЛИТЕ ЗАГЛУШКИ НИЖЕ ---
// import { loadAllRoles, getRoleDataMap } from './utils/roleUtils'; 


// --- Заглушки для утилит (теперь с использованием относительных путей) ---
const loadAllRoles = () => [
    { id: 'villager', name: 'Житель деревни' }, { id: 'investigator', name: 'Сыщик' },
    { id: 'imp', name: 'Бес' }, { id: 'fortune_teller', name: 'Прорицательница' },
    { id: 'juggler', name: 'Жонглер' }, { id: 'mayor', name: 'Мэр' },
    { id: 'soldier', name: 'Солдат' }, { id: 'virgin', name: 'Девственница' },
    { id: 'slayer', name: 'Убийца' }, { id: 'butler', name: 'Дворецкий' },
    { id: 'chef', name: 'Повар' }, { id: 'washerwoman', name: 'Прачка' },
    { id: 'librarian', name: 'Библиотекарь' }, { id: 'empath', name: 'Эмпат' },
    { id: 'ravenkeeper', name: 'Хранитель воронов' }, { id: 'undertaker', name: 'Гробовщик' },
    { id: 'saint', name: 'Святой' }, { id: 'poisoner', name: 'Отравитель' },
    { id: 'spy', name: 'Шпион' }, { id: 'scarlet_woman', name: 'Алая женщина' },
];
// Предполагается, что ваши файлы лежат в /public/icons/role_id.png
const getRoleDataMap = () => ({
    villager: { name: 'Житель деревни', iconUrl: '/icons/villager.png' },
    investigator: { name: 'Сыщик', iconUrl: '/icons/investigator.png' },
    imp: { name: 'Бес', iconUrl: '/icons/imp.png' },
    fortune_teller: { name: 'Прорицательница', iconUrl: '/icons/fortuneteller.png' },
    juggler: { name: 'Жонглер', iconUrl: '/icons/juggler.png' },
    mayor: { name: 'Мэр', iconUrl: '/icons/mayor.png' },
    soldier: { name: 'Солдат', iconUrl: '/icons/soldier.png' },
    virgin: { name: 'Девственница', iconUrl: '/icons/virgin.png' },
    slayer: { name: 'Убийца', iconUrl: '/icons/slayer.png' },
    butler: { name: 'Дворецкий', iconUrl: '/icons/butler.png' },
    chef: { name: 'Повар', iconUrl: '/icons/chef.png' },
    washerwoman: { name: 'Прачка', iconUrl: '/icons/washerwoman.png' },
    librarian: { name: 'Библиотекарь', iconUrl: '/icons/librarian.png' },
    empath: { name: 'Эмпат', iconUrl: '/icons/empath.png' },
    ravenkeeper: { name: 'Хранитель воронов', iconUrl: '/icons/ravenkeeper.png' },
    undertaker: { name: 'Гробовщик', iconUrl: '/icons/undertaker.png' },
    saint: { name: 'Святой', iconUrl: '/icons/saint.png' },
    poisoner: { name: 'Отравитель', iconUrl: '/icons/poisoner.png' },
    spy: { name: 'Шпион', iconUrl: '/icons/spy.png' },
    scarlet_woman: { name: 'Алая женщина', iconUrl: '/icons/scarletwoman.png' },
});
// ----------------------------------------------------------------------


// --- КОМПОНЕНТ: МЕНЮ ДЕЙСТВИЙ ИГРОКА (ПОПАП) ---
const PlayerActionsMenu = ({ player, onClose, onUpdate, onDelete, roleDataMap, isTopHalf, allRoles }) => {
    const availableReminders = ['Mad', 'Poisoned', 'Drunk', 'Was targeted', 'Used ability', 'Protected'];
    const roleData = roleDataMap[player.roleId];

    const positionClasses = isTopHalf 
        ? 'top-full mt-4 animate-in slide-in-from-top' 
        : 'bottom-full mb-4 animate-in slide-in-from-bottom';

    return (
        <div className={`absolute left-1/2 transform -translate-x-1/2 p-3 bg-slate-900 border border-amber-600 rounded-xl shadow-2xl z-40 w-64 ${positionClasses}`}>
            <div className="flex justify-between items-center mb-3">
                <h4 className="text-sm font-bold truncate text-amber-400">{player.name}</h4>
                <button onClick={onClose} className="text-slate-400 hover:text-white"><X size={16} /></button>
            </div>
            
            <section className='mb-3'>
                <label className="block text-[9px] uppercase text-slate-500 font-bold mb-1">Роль: {roleData?.name}</label>
                <select 
                    className="w-full bg-slate-800 border border-slate-700 p-2 rounded-md text-sm"
                    value={player.roleId}
                    onChange={(e) => { 
                        e.stopPropagation();
                        onUpdate(player.id, { roleId: e.target.value });
                    }}
                    onClick={(e) => e.stopPropagation()}
                >
                    {allRoles.map(role => (
                        <option key={role.id} value={role.id}>{role.name}</option>
                    ))}
                </select>
            </section>

            <div className="flex gap-2 mb-3">
                <button 
                    onClick={(e) => { e.stopPropagation(); onUpdate(player.id, { dead: !player.dead }); }}
                    className={`flex-grow p-1 text-xs rounded transition-colors uppercase font-semibold ${player.dead ? 'bg-red-600' : 'bg-slate-700 hover:bg-slate-600'}`}
                >
                    {player.dead ? 'Воскресить' : 'Убить'}
                </button>
                <button 
                    onClick={(e) => { e.stopPropagation(); const newName = prompt(`Новое имя для ${player.name}:`, player.name); if (newName) onUpdate(player.id, { name: newName }); }}
                    className="p-1 bg-slate-700 hover:bg-slate-600 rounded hover:bg-slate-500"
                    title="Редактировать имя"
                >
                    <Edit3 size={14} />
                </button>
                <button 
                    onClick={(e) => { e.stopPropagation(); if(window.confirm(`Удалить ${player.name}?`)) onDelete(player.id); }}
                    className="p-1 bg-red-800 hover:bg-red-700 rounded hover:bg-red-600"
                    title="Удалить игрока"
                >
                    <Trash2 size={14} />
                </button>
            </div>

            <label className="block text-[9px] uppercase text-slate-500 font-bold mb-2">Маркеры:</label>
            <div className="flex flex-wrap gap-1 justify-start">
                {availableReminders.map(reminder => (
                    <div key={reminder} className="w-9 h-9 bg-slate-800 rounded-full flex items-center justify-center text-[8px] border border-dashed border-slate-700 hover:bg-amber-600 cursor-pointer transition-colors" title={reminder}>
                        {reminder.charAt(0)} 
                    </div>
                ))}
            </div>
        </div>
    );
};


// --- КОМПОНЕНТ: ЖЕТОН ИГРОКА (В КРУГУ) ---
const PlayerToken = ({ player, index, totalPlayers, roleDataMap, openMenuId, setOpenMenuId, onUpdate, onDelete, allRoles }) => {
  const angle = (index / totalPlayers) * Math.PI * 2;
  const radius = 220; 
  const x = Math.cos(angle) * radius;
  const y = Math.sin(angle) * radius;
  
  const isMenuOpen = openMenuId === player.id;
  const roleData = roleDataMap[player.roleId];

  const handleClick = (e) => {
    e.stopPropagation(); 
    setOpenMenuId(isMenuOpen ? null : player.id);
  };
  
  const isTopHalf = y < 0;

  return (
    // !!! ИСПРАВЛЕНИЕ ТУТ !!! Динамический z-index контейнера токена
    <div
      className={`absolute transition-all duration-500 ease-out ${isMenuOpen ? 'z-50' : 'z-20'}`} 
      style={{
        left: '50%',
        top: '50%',
        transform: `translate(calc(-50% + ${x}px), calc(-50% + ${y}px))`,
      }}
    >
      <div 
        onClick={handleClick} 
        className={`group relative w-20 h-20 rounded-full flex items-center justify-center cursor-pointer border-2 transition-all shadow-[0_0_20px_rgba(0,0,0,0.5)] ${
          player.dead 
          ? 'border-red-900 grayscale brightness-50' 
          : isMenuOpen ? 'border-white scale-110' : 'border-amber-600 bg-slate-800 hover:scale-110 hover:border-white active:scale-95'
        }`}
      >
        <div className="p-3 w-full h-full flex items-center justify-center">
          {roleData?.iconUrl ? ( 
            <img src={roleData.iconUrl} alt={roleData.name} className="max-w-full max-h-full object-contain" />
          ) : (
            <Users className="text-slate-600" />
          )}
        </div>
        
        <div className="absolute -top-1 -right-1 flex gap-1">
          {player.isDrunk && <div className="bg-amber-500 text-black rounded-full w-6 h-6 flex items-center justify-center text-[10px] shadow-lg border border-black">🥃</div>}
        </div>

        <div className="absolute -bottom-8 left-1/2 -translate-x-1/2 whitespace-nowrap">
           <span className="text-[11px] font-black uppercase tracking-widest text-slate-300 drop-shadow-md bg-black/40 px-2 py-0.5 rounded">
            {player.name}
           </span>
        </div>

        {player.dead && (
          <div className="absolute inset-0 flex items-center justify-center pointer-events-none">
            <div className="absolute w-[110%] h-1 bg-red-600 rotate-45 shadow-lg" />
            <div className="absolute w-[110%] h-1 bg-red-600 -rotate-45 shadow-45" />
          </div>
        )}
      </div>
      
      {isMenuOpen && (
        <PlayerActionsMenu 
            player={player} 
            onClose={() => setOpenMenuId(null)} 
            onUpdate={onUpdate}
            onDelete={onDelete}
            roleDataMap={roleDataMap}
            isTopHalf={isTopHalf}
            allRoles={allRoles}
        />
      )}
    </div>
  );
};


// --- ОСНОВНОЕ ПРИЛОЖЕНИЕ ---
function App() {
  const [isNight, setIsNight] = useState(true);
  const [players, setPlayers] = useState([
    { id: 1, name: "АЛЕКСЕЙ", roleId: "investigator", dead: false, isDrunk: false, isPoisoned: false, notes: '' },
    { id: 2, name: "МАРИЯ", roleId: "imp", dead: false, isDrunk: false, isPoisoned: false, notes: '' },
    { id: 3, name: "ИВАН", roleId: "fortune_teller", dead: true, isDrunk: false, isPoisoned: false, notes: '' },
  ]);
  const [openMenuId, setOpenMenuId] = useState(null); 

  const allRoles = useMemo(() => loadAllRoles(), []);
  const roleDataMap = useMemo(() => getRoleDataMap(), []);

  const updatePlayer = (id, updates) => {
    setPlayers(prev => prev.map(p => p.id === id ? { ...p, ...updates } : p));
  };

  const deletePlayer = (id) => {
    setPlayers(prev => prev.filter(p => p.id !== id));
    setOpenMenuId(null);
  };
  
  const addPlayer = () => {
    const newId = Date.now();
    const newPlayer = { 
      id: newId, 
      name: `ИГРОК ${players.length + 1}`, 
      roleId: 'villager', 
      dead: false, 
      isDrunk: false, 
      isPoisoned: false, 
      notes: '' 
    };
    setPlayers(prev => [...prev, newPlayer]);
    setOpenMenuId(null); 
  };

  return (
    // Убрал onClick={handleStageClick} из этого контейнера
    <div className={`min-h-screen flex overflow-hidden transition-colors duration-1000 ${isNight ? 'bg-[radial-gradient(circle_at_center,_#1e1b4b_0%,_#020617_100%)]' : 'bg-stone-900'}`}>
      
      <div className="relative flex-grow flex flex-col items-center justify-center p-4">
        
        <div className="absolute top-8 left-8 right-8 flex justify-between items-center z-10">
          <div>
            <h1 className="text-3xl font-black text-amber-600 tracking-[0.2em] uppercase italic">Grimoire</h1>
            <p className="text-slate-500 text-xs mt-1">Storyteller Dashboard v4.2</p>
          </div>
          
          <div className="flex gap-4">
            <button 
              onClick={(e) => { e.stopPropagation(); setIsNight(!isNight); }} 
              className={`p-4 rounded-2xl border-2 transition-all shadow-xl ${isNight ? 'bg-indigo-950 border-indigo-500' : 'bg-amber-100 border-amber-500'}`}
            >
              {isNight ? <Moon className="text-indigo-400" /> : <Sun className="text-amber-600" />}
            </button>
          </div>
        </div>

        <div className="relative w-[500px] h-[500px] border-4 border-dashed border-slate-800/50 rounded-full flex items-center justify-center">
            <div className="w-[450px] h-[450px] border border-amber-900/20 rounded-full absolute" />
            
            {players.map((player, index) => (
              <PlayerToken 
                key={player.id} 
                player={player} 
                index={index} 
                totalPlayers={players.length}
                roleDataMap={roleDataMap}
                openMenuId={openMenuId} 
                setOpenMenuId={setOpenMenuId} 
                onUpdate={updatePlayer} 
                onDelete={deletePlayer} 
                allRoles={allRoles}
              />
            ))}

            <button 
              onClick={(e) => { e.stopPropagation(); addPlayer(); }} 
              className="group relative z-10 w-16 h-16 bg-slate-900 border-2 border-slate-700 rounded-full flex items-center justify-center hover:border-amber-500 transition-all shadow-2xl"
            >
              <Plus className="text-slate-500 group-hover:text-amber-500" />
            </button>
        </div>
      </div>
      <div className="pointer-events-none fixed inset-0 opacity-[0.03] mix-blend-overlay bg-[url('https://www.transparenttextures.com')]" />
    </div>
  );
}

export default App;
