# Study-Ranking-System
import React, { useState, useEffect, useMemo } from 'react';
import { 
  AreaChart, Area, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer 
} from 'recharts';
import { Trophy, BookOpen, Zap, Target, Plus, BarChart3, Star, AlertCircle } from 'lucide-react';

const StudyDashboard = () => {
  const [data, setData] = useState(() => {
    const saved = localStorage.getItem('study_tracker_v2');
    return saved ? JSON.parse(saved) : [];
  });
  
  const [subject, setSubject] = useState('');
  const [score, setScore] = useState('');

  useEffect(() => {
    localStorage.setItem('study_tracker_v2', JSON.stringify(data));
  }, [data]);

  // --- Analytical Logic ---
  const stats = useMemo(() => {
    if (data.length === 0) return { avg: 0, latest: 0, streak: 0 };
    
    const avg = (data.reduce((acc, curr) => acc + curr.score, 0) / data.length).toFixed(1);
    
    // Streak Calculation (Simplified)
    const uniqueDays = [...new Set(data.map(item => item.fullDate))];
    const streak = uniqueDays.length; 

    return { avg, latest: data[data.length - 1].score, streak };
  }, [data]);

  const leaderboard = useMemo(() => {
    const now = new Date();
    const getScoreByRange = (days) => {
      const cutoff = now.getTime() - (days * 24 * 60 * 60 * 1000);
      const filtered = data.filter(item => item.timestamp >= cutoff);
      if (filtered.length === 0) return 0;
      return (filtered.reduce((a, b) => a + b.score, 0) / filtered.length).toFixed(1);
    };

    return [
      { period: 'Today', score: getScoreByRange(1) },
      { period: 'Yesterday', score: getScoreByRange(2) },
      { period: 'Last 7 Days', score: getScoreByRange(7) },
    ];
  }, [data]);

  const handleAddScore = (e) => {
    e.preventDefault();
    if (!subject || !score) return;
    const now = new Date();
    const newItem = {
      id: Date.now(),
      subject,
      score: parseFloat(score),
      date: now.toLocaleDateString('en-US', { month: 'short', day: 'numeric' }),
      fullDate: now.toDateString(),
      timestamp: now.getTime()
    };
    setData([...data, newItem]);
    setSubject('');
    setScore('');
  };

  return (
    <div className="min-h-screen p-6 md:p-10 font-['Poppins'] text-slate-800" 
         style={{ background: 'linear-gradient(135deg, #F8F6F2 0%, #EFEAE4 100%)' }}>
      
      <div className="max-w-6xl mx-auto space-y-8">
        
        {/* Header */}
        <div className="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <h1 className="text-4xl font-extrabold tracking-tight text-slate-900">Study Pulse</h1>
            <p className="text-slate-500 font-medium">Master your progress, one subject at a time.</p>
          </div>
          <div className="flex items-center gap-3 px-6 py-3 bg-white/70 backdrop-blur-lg rounded-2xl shadow-sm border border-white/50 transition-all hover:scale-105">
            <Zap className="text-amber-500 fill-amber-500" size={24} />
            <div>
              <p className="text-xs uppercase font-bold text-slate-400 leading-none">Day Streak</p>
              <p className="text-xl font-black text-slate-700">{stats.streak} Days</p>
            </div>
          </div>
        </div>

        {/* Stats & Leaderboard Grid */}
        <div className="grid grid-cols-1 lg:grid-cols-4 gap-6">
          <StatCard title="Average" value={stats.avg} icon={<BarChart3 />} color="bg-[#C8B6E2]" />
          <StatCard title="Last Score" value={stats.latest} icon={<Star />} color="bg-[#BFD8D2]" />
          
          {/* Mini Leaderboard Card */}
          <div className="lg:col-span-2 p-6 bg-white/70 backdrop-blur-md rounded-[20px] shadow-sm border border-white/20">
            <h3 className="text-sm font-bold uppercase text-slate-400 mb-4 flex items-center gap-2">
              <Trophy size={16} /> Performance Leaderboard
            </h3>
            <div className="flex justify-between items-end gap-2">
              {leaderboard.map((item, i) => (
                <div key={i} className="flex-1 text-center space-y-2">
                  <div className="text-2xl font-black text-slate-700">{item.score}</div>
                  <div className="py-1 px-2 rounded-lg bg-[#F3EEE8] text-[10px] font-bold uppercase text-slate-500">
                    {item.period}
                  </div>
                </div>
              ))}
            </div>
          </div>
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
          {/* Left Column: Input & Feedback */}
          <div className="lg:col-span-4 space-y-6">
            <div className="p-8 bg-white/80 backdrop-blur-xl rounded-[25px] shadow-xl shadow-slate-200/50 border border-white transition-all duration-300 hover:shadow-2xl">
              <h3 className="text-xl font-bold mb-6 flex items-center gap-2">
                <Plus className="bg-slate-900 text-white rounded-lg p-1" size={24} /> New Entry
              </h3>
              <form onSubmit={handleAddScore} className="space-y-4">
                <div className="space-y-1">
                  <label className="text-xs font-bold text-slate-400 ml-1">SUBJECT</label>
                  <input 
                    className="w-full px-5 py-4 rounded-2xl bg-[#F3EEE8] border border-transparent focus:bg-white focus:border-[#C8B6E2] outline-none transition-all font-medium"
                    placeholder="e.g. Mathematics"
                    value={subject}
                    onChange={(e) => setSubject(e.target.value)}
                  />
                </div>
                <div className="space-y-1">
                  <label className="text-xs font-bold text-slate-400 ml-1">SCORE (0-10)</label>
                  <input 
                    type="number" step="0.1" max="10"
                    className="w-full px-5 py-4 rounded-2xl bg-[#F3EEE8] border border-transparent focus:bg-white focus:border-[#C8B6E2] outline-none transition-all font-medium"
                    placeholder="e.g. 9.5"
                    value={score}
                    onChange={(e) => setScore(e.target.value)}
                  />
                </div>
                <button className="w-full py-4 bg-slate-900 text-white font-bold rounded-2xl hover:bg-slate-800 transform active:scale-95 transition-all shadow-lg shadow-slate-200">
                  Update Dashboard
                </button>
              </form>
            </div>

            {/* Smart Feedback Card */}
            {data.length > 0 && <FeedbackCard score={stats.latest} />}
          </div>

          {/* Right Column: Chart & Progress */}
          <div className="lg:col-span-8 space-y-6">
            <div className="p-8 bg-white/70 backdrop-blur-md rounded-[25px] border border-white/20 shadow-sm">
              <div className="flex justify-between items-center mb-8">
                <h3 className="text-xl font-bold flex items-center gap-2">
                  <Target className="text-purple-500" /> Weekly Trends
                </h3>
                <div className="text-xs font-bold text-slate-400 px-3 py-1 bg-white rounded-full border">
                  Goal: 7 Sessions/Week
                </div>
              </div>
              
              <div className="h-[320px]">
                <ResponsiveContainer width="100%" height="100%">
                  <AreaChart data={data}>
                    <defs>
                      <linearGradient id="colorScore" x1="0" y1="0" x2="0" y2="1">
                        <stop offset="5%" stopColor="#C8B6E2" stopOpacity={0.4}/>
                        <stop offset="95%" stopColor="#C8B6E2" stopOpacity={0}/>
                      </linearGradient>
                    </defs>
                    <CartesianGrid strokeDasharray="3 3" vertical={false} stroke="#E5DED6" />
                    <XAxis dataKey="date" axisLine={false} tickLine={false} tick={{fill: '#94a3b8', fontSize: 12}} dy={10} />
                    <YAxis domain={[0, 10]} axisLine={false} tickLine={false} tick={{fill: '#94a3b8', fontSize: 12}} />
                    <Tooltip 
                      contentStyle={{ borderRadius: '20px', border: 'none', boxShadow: '0 20px 25px -5px rgb(0 0 0 / 0.1)' }}
                    />
                    <Area type="monotone" dataKey="score" stroke="#C8B6E2" strokeWidth={4} fillOpacity={1} fill="url(#colorScore)" />
                  </AreaChart>
                </ResponsiveContainer>
              </div>

              {/* Progress Bar */}
              <div className="mt-8 pt-6 border-t border-slate-100">
                <div className="flex justify-between items-center mb-3">
                  <span className="text-sm font-bold text-slate-600">Weekly Goal Progress</span>
                  <span className="text-sm font-black text-purple-600">{Math.min(Math.round((data.length/7)*100), 100)}%</span>
                </div>
                <div className="w-full h-4 bg-[#F3EEE8] rounded-full overflow-hidden p-1">
                  <div 
                    className="h-full bg-gradient-to-r from-[#C8B6E2] to-[#BFD8D2] rounded-full transition-all duration-1000"
                    style={{ width: `${Math.min((data.length / 7) * 100, 100)}%` }}
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

// Helper Components
const StatCard = ({ title, value, icon, color }) => (
  <div className="p-6 bg-white/70 backdrop-blur-md rounded-[20px] shadow-sm border border-white/20 flex items-center gap-5 transition-transform hover:-translate-y-1">
    <div className={`p-4 rounded-2xl ${color} text-white shadow-lg shadow-slate-200`}>
      {React.cloneElement(icon, { size: 28 })}
    </div>
    <div>
      <p className="text-[10px] uppercase font-black text-slate-400 tracking-widest">{title}</p>
      <p className="text-2xl font-black text-slate-800">{value}</p>
    </div>
  </div>
);

const FeedbackCard = ({ score }) => {
  const getMeta = (s) => {
    if (s >= 8) return { msg: "Phenomenal! You're crushing your goals. Keep that momentum high!", color: "text-purple-700", bg: "bg-purple-50", border: "border-purple-100" };
    if (s >= 6) return { msg: "Good progress! Identify the tricky topics and give them a quick review.", color: "text-teal-700", bg: "bg-teal-50", border: "border-teal-100" };
    return { msg: "Warning: Your scores are dipping. Let's revisit the basics and try a new study method.", color: "text-orange-700", bg: "bg-orange-50", border: "border-orange-100" };
  };
  const meta = getMeta(score);
  return (
    <div className={`p-6 rounded-[25px] border-2 ${meta.bg} ${meta.border} flex flex-col gap-3 animate-in slide-in-from-left-4 duration-500`}>
      <div className="flex items-center gap-2 font-bold text-sm uppercase tracking-tighter">
        <AlertCircle size={18} /> Smart Coach
      </div>
      <p className={`text-sm font-semibold leading-relaxed ${meta.color}`}>{meta.msg}</p>
    </div>
  );
};

export default StudyDashboard;
