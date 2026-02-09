import React, { useState, useEffect } from 'react';
import { Layout, Server, PlusCircle, User, Shield, Power, Activity, Terminal, Cpu, HardDrive } from 'lucide-react';

const GameDashboard = () => {
  const [users, setUsers] = useState([]);
  const [currentUser, setCurrentUser] = useState(null);
  const [view, setView] = useState('login'); // login, dashboard, create, admin, console
  const [servers, setServers] = useState([]);
  const [selectedServer, setSelectedServer] = useState(null);

  // Registration Logic: First user becomes Super Admin
  const handleRegister = (username) => {
    const isFirstUser = users.length === 0;
    const newUser = {
      id: Date.now(),
      username,
      role: isFirstUser ? 'Super Admin' : 'Regular User',
      isAdmin: isFirstUser
    };
    setUsers([...users, newUser]);
    setCurrentUser(newUser);
    setView('dashboard');
  };

  const toggleBot = (serverId) => {
    setServers(servers.map(s => 
      s.id === serverId ? { ...s, bot247: !s.bot247 } : s
    ));
  };

  return (
    <div className="min-h-screen bg-[#0d1117] text-white font-['Inter']">
      <style>{`@import url('https://fonts.googleapis.com/css2?family=Bangers&family=Inter:wght@400;600&display=swap'); 
        h1, h2 { font-family: 'Bangers', cursive; letter-spacing: 1px; }`}</style>

      {/* Auth View */}
      {view === 'login' && (
        <div className="flex flex-col items-center justify-center h-screen p-6">
          <h1 className="text-5xl text-blue-500 mb-8">PteroMobile</h1>
          <div className="bg-[#161b22] p-8 rounded-xl border border-gray-800 w-full max-w-md">
            <input id="username" type="text" placeholder="Username" className="w-full p-3 bg-[#0d1117] border border-gray-700 rounded mb-4 focus:outline-none focus:border-blue-500" />
            <button 
              onClick={() => handleRegister(document.getElementById('username').value)}
              className="w-full bg-blue-600 hover:bg-blue-700 p-3 rounded font-bold transition"
            >
              Get Started
            </button>
            <p className="text-gray-500 text-xs mt-4 text-center">First user will automatically gain Admin privileges.</p>
          </div>
        </div>
      )}

      {/* Main App Content */}
      {view !== 'login' && (
        <div className="pb-24">
          {/* Header */}
          <header className="p-5 border-b border-gray-800 flex justify-between items-center bg-[#161b22] sticky top-0 z-10">
            <h1 className="text-2xl text-blue-500">PteroMobile</h1>
            {currentUser?.isAdmin && (
              <button onClick={() => setView('admin')} className="p-2 bg-red-500/10 text-red-500 rounded-lg">
                <Shield size={20} />
              </button>
            )}
          </header>

          <main className="p-4">
            {/* Dashboard View */}
            {view === 'dashboard' && (
              <div className="space-y-4">
                <h2 className="text-xl">Your Servers</h2>
                {servers.length === 0 ? (
                  <div className="text-gray-500 text-center py-10">No servers found. Create one to start.</div>
                ) : (
                  servers.map(server => (
                    <div key={server.id} onClick={() => {setSelectedServer(server); setView('console');}} className="bg-[#161b22] p-4 rounded-xl border border-gray-800 flex justify-between items-center">
                      <div>
                        <h3 className="font-bold text-lg">{server.name}</h3>
                        <p className="text-xs text-gray-400">{server.ram}MB RAM • {server.cpu}% CPU</p>
                      </div>
                      <div className={`h-3 w-3 rounded-full ${server.status === 'online' ? 'bg-green-500' : 'bg-red-500'}`}></div>
                    </div>
                  ))
                )}
              </div>
            )}

            {/* Create Server View */}
            {view === 'create' && (
              <div className="space-y-6">
                <h2 className="text-xl">Deploy New Server</h2>
                <div className="bg-[#161b22] p-6 rounded-xl space-y-4">
                  <div>
                    <label className="block text-sm text-gray-400 mb-2">Server Name</label>
                    <input id="sname" type="text" className="w-full p-3 bg-[#0d1117] border border-gray-700 rounded" placeholder="My Survival Server" />
                  </div>
                  <div>
                    <label className="block text-sm text-gray-400 mb-2">CPU Allocation (%)</label>
                    <input type="range" className="w-full accent-blue-500" />
                  </div>
                  <div>
                    <label className="block text-sm text-gray-400 mb-2">RAM Allocation (MB)</label>
                    <input type="range" min="512" max="8192" className="w-full accent-blue-500" />
                  </div>
                  <button 
                    onClick={() => {
                      const name = document.getElementById('sname').value;
                      setServers([...servers, { id: Date.now(), name, cpu: 100, ram: 2048, status: 'online', bot247: false }]);
                      setView('dashboard');
                    }}
                    className="w-full bg-green-600 p-3 rounded font-bold"
                  >
                    Launch Server
                  </button>
                </div>
              </div>
            )}

            {/* Console & 24/7 Bot View */}
            {view === 'console' && selectedServer && (
              <div className="space-y-4">
                <div className="flex justify-between items-center">
                  <h2 className="text-xl">{selectedServer.name}</h2>
                  <button onClick={() => setView('dashboard')} className="text-sm text-blue-500">Back</button>
                </div>
                
                {/* 24/7 Bot Toggle */}
                <div className="bg-[#161b22] p-4 rounded-xl border border-blue-500/30 flex justify-between items-center">
                  <div>
                    <p className="font-bold">24/7 AFK Bot</p>
                    <p className="text-xs text-gray-400">Keep server alive even when empty</p>
                  </div>
                  <button 
                    onClick={() => toggleBot(selectedServer.id)}
                    className={`w-12 h-6 rounded-full transition-colors relative ${selectedServer.bot247 ? 'bg-green-500' : 'bg-gray-700'}`}
                  >
                    <div className={`absolute top-1 w-4 h-4 bg-white rounded-full transition-all ${selectedServer.bot247 ? 'left-7' : 'left-1'}`}></div>
                  </button>
                </div>

                {/* Control Actions */}
                <div className="grid grid-cols-3 gap-2">
                  <button className="bg-green-600 p-4 rounded-lg flex flex-col items-center justify-center gap-1"><Power size={20}/> <span className="text-[10px]">START</span></button>
                  <button className="bg-yellow-600 p-4 rounded-lg flex flex-col items-center justify-center gap-1"><Activity size={20}/> <span className="text-[10px]">RESTART</span></button>
                  <button className="bg-red-600 p-4 rounded-lg flex flex-col items-center justify-center gap-1"><Power size={20}/> <span className="text-[10px]">STOP</span></button>
                </div>

                {/* Real-time Console */}
                <div className="bg-black p-4 rounded-lg font-mono text-xs h-64 overflow-y-auto border border-gray-800">
                  <p className="text-green-400">[System] Server marked as STARTING...</p>
                  <p className="text-white">[Console] Loading libraries, please wait...</p>
                  <p className="text-white">[Console] Default game server initialized.</p>
                  <p className={`${selectedServer.bot247 ? 'text-blue-400' : 'hidden'}`}>[Bot] 24/7 AFK Bot is now keeping the instance alive.</p>
                </div>
              </div>
            )}

            {/* Admin Panel */}
            {view === 'admin' && (
              <div className="space-y-4">
                <h2 className="text-xl text-red-500">System Administration</h2>
                <div className="grid grid-cols-2 gap-4">
                  <div className="bg-[#161b22] p-4 rounded-xl border border-gray-800">
                    <p className="text-gray-400 text-xs uppercase">Total Users</p>
                    <p className="text-2xl font-bold">{users.length}</p>
                  </div>
                  <div className="bg-[#161b22] p-4 rounded-xl border border-gray-800">
                    <p className="text-gray-400 text-xs uppercase">Active Servers</p>
                    <p className="text-2xl font-bold">{servers.length}</p>
                  </div>
                </div>
                <div className="bg-[#161b22] rounded-xl overflow-hidden border border-gray-800">
                  <table className="w-full text-left text-sm">
                    <thead className="bg-[#0d1117] text-gray-400">
                      <tr>
                        <th className="p-3">User</th>
                        <th className="p-3">Role</th>
                      </tr>
                    </thead>
                    <tbody>
                      {users.map(u => (
                        <tr key={u.id} className="border-t border-gray-800">
                          <td className="p-3">{u.username}</td>
                          <td className="p-3"><span className={`px-2 py-1 rounded-text-xs ${u.isAdmin ? 'bg-red-500/20 text-red-400' : 'bg-blue-500/20 text-blue-400'}`}>{u.role}</span></td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            )}
          </main>

          {/* Bottom Navigation (Mobile Optimized) */}
          <nav className="fixed bottom-0 w-full bg-[#161b22] border-t border-gray-800 flex justify-around p-4 z-20">
            <button onClick={() => setView('dashboard')} className={`flex flex-col items-center ${view === 'dashboard' ? 'text-blue-500' : 'text-gray-500'}`}>
              <Layout size={24} />
              <span className="text-[10px] mt-1">Dashboard</span>
            </button>
            <button onClick={() => setView('create')} className={`flex flex-col items-center ${view === 'create' ? 'text-blue-500' : 'text-gray-500'}`}>
              <PlusCircle size={24} />
              <span className="text-[10px] mt-1">Create</span>
            </button>
            <button className="flex flex-col items-center text-gray-500">
              <User size={24} />
              <span className="text-[10px] mt-1">Profile</span>
            </button>
          </nav>
        </div>
      )}
    </div>
  );
};

export default GameDashboard;
