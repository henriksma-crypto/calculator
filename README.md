# calculator
```react
import React, { useState, useEffect, useRef } from 'react';
import { 
  Calculator, 
  RotateCcw, 
  History, 
  Trash2, 
  Sun, 
  Moon, 
  Scale, 
  Ruler, 
  Thermometer,
  Sparkles,
  ChevronRight,
  ChevronLeft
} from 'lucide-react';

export default function App() {
  // Tilstands-styring (State)
  const [display, setDisplay] = useState('0');
  const [equation, setEquation] = useState('');
  const [history, setHistory] = useState(() => {
    const saved = localStorage.getItem('calc_history');
    return saved ? JSON.parse(saved) : [];
  });
  const [showHistory, setShowHistory] = useState(false);
  const [mode, setMode] = useState('standard'); // 'standard' | 'scientific' | 'converter'
  const [theme, setTheme] = useState('dark'); // 'dark' | 'light'
  
  // Konverteringstilstand
  const [convType, setConvType] = useState('length'); // 'length' | 'weight' | 'temp'
  const [convValue, setConvValue] = useState('1');
  const [convFrom, setConvFrom] = useState('m');
  const [convTo, setConvTo] = useState('km');
  const [convResult, setConvResult] = useState('');

  // Lagre historikk i LocalStorage ved endring
  useEffect(() => {
    localStorage.setItem('calc_history', JSON.stringify(history));
  }, [history]);

  // Håndter konvertering automatisk når input eller enheter endres
  useEffect(() => {
    performConversion();
  }, [convValue, convFrom, convTo, convType]);

  // Tema-bytte
  const toggleTheme = () => {
    setTheme(prev => prev === 'dark' ? 'light' : 'dark');
  };

  // Funksjon for å håndtere standard tastetrykk
  const handleNumber = (num) => {
    if (display === '0' || display === 'Error') {
      setDisplay(num);
    } else {
      setDisplay(display + num);
    }
  };

  const handleOperator = (op) => {
    if (display === 'Error') return;
    
    // Erstatt visuelle operatorer med matematiske i bakgrunnen om nødvendig
    let lastChar = display.slice(-1);
    if (['+', '-', '×', '÷', '%'].includes(lastChar)) {
      setDisplay(display.slice(0, -1) + op);
    } else {
      setDisplay(display + op);
    }
  };

  const handleClear = () => {
    setDisplay('0');
    setEquation('');
  };

  const handleDelete = () => {
    if (display.length > 1) {
      setDisplay(display.slice(0, -1));
    } else {
      setDisplay('0');
    }
  };

  // Trygg evaluering av matematisk uttrykk
  const calculateResult = () => {
    try {
      let calcExpr = display
        .replace(/×/g, '*')
        .replace(/÷/g, '/')
        .replace(/π/g, Math.PI.toString())
        .replace(/e/g, Math.E.toString());

      // Håndtering av vitenskapelige funksjoner
      calcExpr = calcExpr
        .replace(/sin\(/g, 'Math.sin(')
        .replace(/cos\(/g, 'Math.cos(')
        .replace(/tan\(/g, 'Math.tan(')
        .replace(/log\(/g, 'Math.log10(')
        .replace(/ln\(/g, 'Math.log(')
        .replace(/√\(/g, 'Math.sqrt(')
        .replace(/\^/g, '**');

      // Sikkerhetssjekk for kun tillatte tegn
      if (/[^-0-9+*/().%\sMath.sinecos]/.test(calcExpr.replace(/Math\.(sin|cos|tan|log10|log|sqrt|PI|E)/g, ''))) {
        throw new Error('Ugyldig input');
      }

      // Sjekk for ubalanserte parenteser og lukk dem automatisk
      const openBrackets = (calcExpr.match(/\(/g) || []).length;
      const closeBrackets = (calcExpr.match(/\)/g) || []).length;
      if (openBrackets > closeBrackets) {
        calcExpr += ')'.repeat(openBrackets - closeBrackets);
      }

      // Kjør beregning
      const res = Function(`"use strict"; return (${calcExpr})`)();
      
      if (isNaN(res) || !isFinite(res)) {
        throw new Error('Matematisk feil');
      }

      const formattedResult = Number(res.toFixed(8)).toString(); // Unngå lange flyttallsproblemer
      
      setEquation(display + ' =');
      setDisplay(formattedResult);

      // Legg til i historikk
      setHistory(prev => [
        { id: Date.now(), eq: display, res: formattedResult },
        ...prev.slice(0, 19) // Bevar de siste 20 utregningene
      ]);

    } catch (err) {
      setDisplay('Error');
    }
  };

  // Vitenskapelige spesialfunksjoner
  const handleScientificAction = (action) => {
    if (display === 'Error') return;

    switch(action) {
      case 'sin':
      case 'cos':
      case 'tan':
      case 'log':
      case 'ln':
        if (display === '0') {
          setDisplay(`${action}(`);
        } else {
          setDisplay(`${display}${action}(`);
        }
        break;
      case 'sqrt':
        if (display === '0') {
          setDisplay('√(');
        } else {
          setDisplay(`${display}√(`);
        }
        break;
      case 'pi':
        if (display === '0') setDisplay('π');
        else setDisplay(display + 'π');
        break;
      case 'e':
        if (display === '0') setDisplay('e');
        else setDisplay(display + 'e');
        break;
      case 'pow':
        setDisplay(display + '^');
        break;
      case 'bracketOpen':
        if (display === '0') setDisplay('(');
        else setDisplay(display + '(');
        break;
      case 'bracketClose':
        if (display === '0') setDisplay(')');
        else setDisplay(display + ')');
        break;
      default:
        break;
    }
  };

  // Enhetskonvertering logikk
  const conversionFactors = {
    length: {
      mm: 0.001,
      cm: 0.01,
      m: 1,
      km: 1000,
      inch: 0.0254,
      ft: 0.3048,
      mi: 1609.34
    },
    weight: {
      g: 0.001,
      kg: 1,
      tonn: 1000,
      oz: 0.0283495,
      lb: 0.453592
    }
  };

  const performConversion = () => {
    const val = parseFloat(convValue);
    if (isNaN(val)) {
      setConvResult('Ugyldig verdi');
      return;
    }

    if (convType === 'temp') {
      let tempInC;
      // Først konverter til Celsius
      if (convFrom === 'C') tempInC = val;
      else if (convFrom === 'F') tempInC = (val - 32) * 5/9;
      else if (convFrom === 'K') tempInC = val - 273.15;

      // Deretter til målenheten
      let finalTemp;
      if (convTo === 'C') finalTemp = tempInC;
      else if (convTo === 'F') finalTemp = (tempInC * 9/5) + 32;
      else if (convTo === 'K') finalTemp = tempInC + 273.15;

      setConvResult(Number(finalTemp.toFixed(4)).toString());
    } else {
      // Standard lineær konvertering via basisenhet (meter eller kg)
      const factors = conversionFactors[convType];
      const valInBase = val * factors[convFrom];
      const finalVal = valInBase / factors[convTo];
      setConvResult(Number(finalVal.toFixed(6)).toString());
    }
  };

  const changeConvType = (type) => {
    setConvType(type);
    if (type === 'length') {
      setConvFrom('m');
      setConvTo('km');
    } else if (type === 'weight') {
      setConvFrom('kg');
      setConvTo('g');
    } else if (type === 'temp') {
      setConvFrom('C');
      setConvTo('F');
    }
  };

  const clearHistory = () => {
    setHistory([]);
  };

  return (
    <div className={`min-h-screen transition-colors duration-300 flex flex-col items-center justify-center p-4 ${theme === 'dark' ? 'bg-[#0f172a] text-slate-100' : 'bg-slate-50 text-slate-800'}`}>
      
      {/* Hovedbeholder */}
      <div className={`w-full max-w-md rounded-3xl shadow-2xl overflow-hidden border transition-all duration-300 ${theme === 'dark' ? 'bg-[#1e293b]/95 border-slate-700/50 shadow-[#0000007c]' : 'bg-white border-slate-200 shadow-slate-300/50'}`}>
        
        {/* Header / Topplinje */}
        <div className="flex items-center justify-between px-6 py-4 border-b border-dashed border-slate-500/20">
          <div className="flex items-center gap-2">
            <div className={`p-1.5 rounded-lg ${theme === 'dark' ? 'bg-indigo-500/20 text-indigo-400' : 'bg-indigo-100 text-indigo-600'}`}>
              <Calculator size={18} />
            </div>
            <span className="font-bold tracking-wide text-sm uppercase">Kalkulator</span>
          </div>

          {/* Modusvelgere */}
          <div className="flex items-center gap-1 bg-slate-500/10 p-1 rounded-xl text-xs font-semibold">
            <button 
              onClick={() => setMode('standard')} 
              className={`px-2.5 py-1 rounded-lg transition-all ${mode === 'standard' ? (theme === 'dark' ? 'bg-slate-700 text-indigo-400' : 'bg-white text-indigo-600 shadow-sm') : 'opacity-70'}`}
            >
              Standard
            </button>
            <button 
              onClick={() => setMode('scientific')} 
              className={`px-2.5 py-1 rounded-lg transition-all ${mode === 'scientific' ? (theme === 'dark' ? 'bg-slate-700 text-indigo-400' : 'bg-white text-indigo-600 shadow-sm') : 'opacity-70'}`}
            >
              Vitenskapelig
            </button>
            <button 
              onClick={() => setMode('converter')} 
              className={`px-2.5 py-1 rounded-lg transition-all ${mode === 'converter' ? (theme === 'dark' ? 'bg-slate-700 text-indigo-400' : 'bg-white text-indigo-600 shadow-sm') : 'opacity-70'}`}
            >
              Konverterer
            </button>
          </div>

          {/* Tema-veksler */}
          <button 
            onClick={toggleTheme} 
            className={`p-2 rounded-xl transition-colors hover:bg-slate-500/10 ${theme === 'dark' ? 'text-amber-400' : 'text-slate-600'}`}
          >
            {theme === 'dark' ? <Sun size={18} /> : <Moon size={18} />}
          </button>
        </div>

        {/* --- STANDARD & VITENSKAPELIG SKJERM-OMRÅDE --- */}
        {mode !== 'converter' && (
          <div className={`p-6 flex flex-col justify-end min-h-[140px] text-right transition-colors ${theme === 'dark' ? 'bg-slate-900/40' : 'bg-slate-50/50'}`}>
            <div className="text-sm opacity-60 min-h-[20px] font-mono tracking-tight overflow-x-auto whitespace-nowrap">
              {equation}
            </div>
            <div className="text-4xl font-semibold font-mono tracking-tight overflow-x-auto whitespace-nowrap mt-2 select-all scrollbar-none">
              {display}
            </div>
          </div>
        )}

        {/* --- ENHETSKONVERTERER SKJERM-OMRÅDE --- */}
        {mode === 'converter' && (
          <div className={`p-6 transition-colors ${theme === 'dark' ? 'bg-slate-900/40' : 'bg-slate-50/50'}`}>
            {/* Kategori-velger */}
            <div className="grid grid-cols-3 gap-2 mb-4">
              <button 
                onClick={() => changeConvType('length')}
                className={`flex flex-col items-center gap-1 p-2 rounded-xl border text-xs font-semibold transition-all ${convType === 'length' ? 'border-indigo-500 bg-indigo-500/10 text-indigo-400' : 'border-transparent opacity-60'}`}
              >
                <Ruler size={16} />
                Lengde
              </button>
              <button 
                onClick={() => changeConvType('weight')}
                className={`flex flex-col items-center gap-1 p-2 rounded-xl border text-xs font-semibold transition-all ${convType === 'weight' ? 'border-indigo-500 bg-indigo-500/10 text-indigo-400' : 'border-transparent opacity-60'}`}
              >
                <Scale size={16} />
                Vekt
              </button>
              <button 
                onClick={() => changeConvType('temp')}
                className={`flex flex-col items-center gap-1 p-2 rounded-xl border text-xs font-semibold transition-all ${convType === 'temp' ? 'border-indigo-500 bg-indigo-500/10 text-indigo-400' : 'border-transparent opacity-60'}`}
              >
                <Thermometer size={16} />
                Temperatur
              </button>
            </div>

            {/* Konverterings-inputs */}
            <div className="space-y-3">
              <div className="flex items-center gap-2">
                <input 
                  type="number" 
                  value={convValue}
                  onChange={(e) => setConvValue(e.target.value)}
                  className={`w-1/2 p-2.5 rounded-xl font-mono text-lg font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-white text-slate-800 border'}`}
                  placeholder="Verdi"
                />
                <select 
                  value={convFrom} 
                  onChange={(e) => setConvFrom(e.target.value)}
                  className={`w-1/2 p-2.5 rounded-xl text-sm font-semibold focus:outline-none ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-white text-slate-800 border'}`}
                >
                  {convType === 'length' && (
                    <>
                      <option value="mm">Millimeter (mm)</option>
                      <option value="cm">Centimeter (cm)</option>
                      <option value="m">Meter (m)</option>
                      <option value="km">Kilometer (km)</option>
                      <option value="inch">Tommer (inch)</option>
                      <option value="ft">Fot (ft)</option>
                      <option value="mi">Miles (mi)</option>
                    </>
                  )}
                  {convType === 'weight' && (
                    <>
                      <option value="g">Gram (g)</option>
                      <option value="kg">Kilogram (kg)</option>
                      <option value="tonn">Tonn</option>
                      <option value="oz">Ounce (oz)</option>
                      <option value="lb">Pund (lb)</option>
                    </>
                  )}
                  {convType === 'temp' && (
                    <>
                      <option value="C">Celsius (°C)</option>
                      <option value="F">Fahrenheit (°F)</option>
                      <option value="K">Kelvin (K)</option>
                    </>
                  )}
                </select>
              </div>

              <div className="flex justify-center text-slate-400 py-1">
                <div className="rotate-90 md:rotate-0">
                  <ChevronRight size={20} className="transform rotate-90" />
                </div>
              </div>

              <div className="flex items-center gap-2">
                <div className={`w-1/2 p-2.5 rounded-xl font-mono text-lg font-semibold overflow-hidden text-ellipsis ${theme === 'dark' ? 'bg-slate-800/50 text-indigo-300' : 'bg-slate-100 text-indigo-600'}`}>
                  {convResult || '0'}
                </div>
                <select 
                  value={convTo} 
                  onChange={(e) => setConvTo(e.target.value)}
                  className={`w-1/2 p-2.5 rounded-xl text-sm font-semibold focus:outline-none ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-white text-slate-800 border'}`}
                >
                  {convType === 'length' && (
                    <>
                      <option value="mm">Millimeter (mm)</option>
                      <option value="cm">Centimeter (cm)</option>
                      <option value="m">Meter (m)</option>
                      <option value="km">Kilometer (km)</option>
                      <option value="inch">Tommer (inch)</option>
                      <option value="ft">Fot (ft)</option>
                      <option value="mi">Miles (mi)</option>
                    </>
                  )}
                  {convType === 'weight' && (
                    <>
                      <option value="g">Gram (g)</option>
                      <option value="kg">Kilogram (kg)</option>
                      <option value="tonn">Tonn</option>
                      <option value="oz">Ounce (oz)</option>
                      <option value="lb">Pund (lb)</option>
                    </>
                  )}
                  {convType === 'temp' && (
                    <>
                      <option value="C">Celsius (°C)</option>
                      <option value="F">Fahrenheit (°F)</option>
                      <option value="K">Kelvin (K)</option>
                    </>
                  )}
                </select>
              </div>
            </div>
          </div>
        )}

        {/* --- KNAPPEPANEL FOR STANDARD / VITENSKAPELIG --- */}
        {mode !== 'converter' && (
          <div className="p-6">
            
            {/* Vitenskapelig panel (Viser ekstra rader hvis modus er scientific) */}
            {mode === 'scientific' && (
              <div className="grid grid-cols-5 gap-2.5 mb-3 animate-fadeIn">
                <button onClick={() => handleScientificAction('sin')} className={`p-3 rounded-2xl text-xs font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>sin</button>
                <button onClick={() => handleScientificAction('cos')} className={`p-3 rounded-2xl text-xs font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>cos</button>
                <button onClick={() => handleScientificAction('tan')} className={`p-3 rounded-2xl text-xs font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>tan</button>
                <button onClick={() => handleScientificAction('bracketOpen')} className={`p-3 rounded-2xl text-sm font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-slate-300 hover:bg-slate-800' : 'bg-slate-200 text-slate-700 hover:bg-slate-300'}`}>(</button>
                <button onClick={() => handleScientificAction('bracketClose')} className={`p-3 rounded-2xl text-sm font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-slate-300 hover:bg-slate-800' : 'bg-slate-200 text-slate-700 hover:bg-slate-300'}`}>)</button>

                <button onClick={() => handleScientificAction('log')} className={`p-3 rounded-2xl text-xs font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>log</button>
                <button onClick={() => handleScientificAction('ln')} className={`p-3 rounded-2xl text-xs font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>ln</button>
                <button onClick={() => handleScientificAction('sqrt')} className={`p-3 rounded-2xl text-xs font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>√</button>
                <button onClick={() => handleScientificAction('pi')} className={`p-3 rounded-2xl text-sm font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>π</button>
                <button onClick={() => handleScientificAction('e')} className={`p-3 rounded-2xl text-sm font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800/80 text-teal-400 hover:bg-slate-800' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}>e</button>
              </div>
            )}

            {/* Standard talltastatur */}
            <div className="grid grid-cols-4 gap-3">
              {/* Rad 1 */}
              <button 
                onClick={handleClear} 
                className={`p-4 rounded-2xl text-base font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-rose-500/20 text-rose-400 hover:bg-rose-500/30' : 'bg-rose-100 text-rose-600 hover:bg-rose-200'}`}
              >
                C
              </button>
              <button 
                onClick={handleDelete} 
                className={`p-4 rounded-2xl text-sm font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-slate-300 hover:bg-slate-700' : 'bg-slate-200 text-slate-700 hover:bg-slate-300'}`}
              >
                Del
              </button>
              {mode === 'scientific' ? (
                <button 
                  onClick={() => handleScientificAction('pow')} 
                  className={`p-4 rounded-2xl text-sm font-bold font-mono transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-teal-400 hover:bg-slate-700' : 'bg-slate-200 text-teal-700 hover:bg-slate-300'}`}
                >
                  xʸ
                </button>
              ) : (
                <button 
                  onClick={() => handleOperator('%')} 
                  className={`p-4 rounded-2xl text-sm font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-slate-300 hover:bg-slate-700' : 'bg-slate-200 text-slate-700 hover:bg-slate-300'}`}
                >
                  %
                </button>
              )}
              <button 
                onClick={() => handleOperator('÷')} 
                className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-indigo-500/20 text-indigo-400 hover:bg-indigo-500/30' : 'bg-indigo-100 text-indigo-600 hover:bg-indigo-200'}`}
              >
                ÷
              </button>

              {/* Rad 2 */}
              <button onClick={() => handleNumber('7')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>7</button>
              <button onClick={() => handleNumber('8')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>8</button>
              <button onClick={() => handleNumber('9')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>9</button>
              <button 
                onClick={() => handleOperator('×')} 
                className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-indigo-500/20 text-indigo-400 hover:bg-indigo-500/30' : 'bg-indigo-100 text-indigo-600 hover:bg-indigo-200'}`}
              >
                ×
              </button>

              {/* Rad 3 */}
              <button onClick={() => handleNumber('4')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>4</button>
              <button onClick={() => handleNumber('5')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>5</button>
              <button onClick={() => handleNumber('6')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>6</button>
              <button 
                onClick={() => handleOperator('-')} 
                className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-indigo-500/20 text-indigo-400 hover:bg-indigo-500/30' : 'bg-indigo-100 text-indigo-600 hover:bg-indigo-200'}`}
              >
                -
              </button>

              {/* Rad 4 */}
              <button onClick={() => handleNumber('1')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>1</button>
              <button onClick={() => handleNumber('2')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>2</button>
              <button onClick={() => handleNumber('3')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>3</button>
              <button 
                onClick={() => handleOperator('+')} 
                className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-indigo-500/20 text-indigo-400 hover:bg-indigo-500/30' : 'bg-indigo-100 text-indigo-600 hover:bg-indigo-200'}`}
              >
                +
              </button>

              {/* Rad 5 */}
              <button onClick={() => handleNumber('0')} className="col-span-2 p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 text-left pl-7 text-white bg-slate-800 hover:bg-slate-700 dark:bg-slate-800 dark:hover:bg-slate-700 dark:text-white light:bg-slate-100 light:hover:bg-slate-200 light:text-slate-800 select-none">
                {/* Fallback for dynamisk tema- styling på utvidet knapp */}
                <span className={theme === 'dark' ? 'text-white' : 'text-slate-800'}>0</span>
              </button>
              <button onClick={() => handleNumber('.')} className={`p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 hover:bg-slate-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-800'}`}>,</button>
              <button 
                onClick={calculateResult} 
                className="p-4 rounded-2xl text-lg font-bold transition-transform active:scale-95 bg-indigo-600 hover:bg-indigo-500 text-white shadow-lg shadow-indigo-600/30"
              >
                =
              </button>
            </div>
          </div>
        )}

        {/* --- KNAPPEPANEL FOR ENHETSKONVERTERER --- */}
        {mode === 'converter' && (
          <div className="p-6 pt-0">
            {/* Standard numerisk inntasting for konvertereren direkte på skjerm */}
            <div className="grid grid-cols-4 gap-3">
              <button onClick={() => setConvValue(prev => prev === '0' ? '7' : prev + '7')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>7</button>
              <button onClick={() => setConvValue(prev => prev === '0' ? '8' : prev + '8')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>8</button>
              <button onClick={() => setConvValue(prev => prev === '0' ? '9' : prev + '9')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>9</button>
              <button onClick={() => setConvValue('0')} className={`p-3.5 rounded-2xl text-sm font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-rose-500/20 text-rose-400' : 'bg-rose-100 text-rose-600'}`}>Nullstill</button>

              <button onClick={() => setConvValue(prev => prev === '0' ? '4' : prev + '4')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>4</button>
              <button onClick={() => setConvValue(prev => prev === '0' ? '5' : prev + '5')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>5</button>
              <button onClick={() => setConvValue(prev => prev === '0' ? '6' : prev + '6')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>6</button>
              <button onClick={() => setConvValue(prev => prev.length > 1 ? prev.slice(0, -1) : '0')} className={`p-3.5 rounded-2xl text-sm font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-slate-300' : 'bg-slate-200 text-slate-700'}`}>Slett</button>

              <button onClick={() => setConvValue(prev => prev === '0' ? '1' : prev + '1')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>1</button>
              <button onClick={() => setConvValue(prev => prev === '0' ? '2' : prev + '2')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>2</button>
              <button onClick={() => setConvValue(prev => prev === '0' ? '3' : prev + '3')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>3</button>
              <button onClick={() => setConvValue(prev => prev.includes('-') ? prev.replace('-', '') : '-' + prev)} className={`p-3.5 rounded-2xl text-base font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-slate-300' : 'bg-slate-200 text-slate-700'}`}>±</button>

              <button onClick={() => setConvValue(prev => prev === '0' ? '0' : prev + '0')} className="col-span-2 p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 text-center bg-slate-800 hover:bg-slate-700 dark:bg-slate-800 dark:text-white light:bg-slate-100 light:text-slate-800 select-none">
                <span className={theme === 'dark' ? 'text-white' : 'text-slate-800'}>0</span>
              </button>
              <button onClick={() => setConvValue(prev => prev.includes('.') ? prev : prev + '.')} className={`p-3.5 rounded-2xl text-lg font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-slate-800 text-white' : 'bg-slate-100 text-slate-800'}`}>,</button>
              <button onClick={() => {
                // Bytt om kilde og mål
                const currentFrom = convFrom;
                setConvFrom(convTo);
                setConvTo(currentFrom);
              }} className={`p-3.5 rounded-2xl text-xs font-bold transition-transform active:scale-95 ${theme === 'dark' ? 'bg-indigo-500/20 text-indigo-400' : 'bg-indigo-100 text-indigo-600'}`}>Bytt</button>
            </div>
          </div>
        )}

        {/* --- BUNNLINJE / HISTORIKK VEKSLER --- */}
        <div className="px-6 py-4 border-t border-slate-500/10 flex items-center justify-between">
          <button 
            onClick={() => setShowHistory(!showHistory)}
            className="flex items-center gap-1.5 text-xs font-semibold opacity-70 hover:opacity-100 transition-opacity"
          >
            <History size={14} />
            {showHistory ? 'Skjul historikk' : 'Vis historikk'}
          </button>
          
          <div className="text-xs opacity-50 flex items-center gap-1">
            <Sparkles size={10} className="text-indigo-400" />
            <span>Kalkulator Pro v2.5</span>
          </div>
        </div>

        {/* --- HISTORIKK SKUFF (DRA OPP/NED) --- */}
        {showHistory && (
          <div className={`border-t transition-all duration-300 animate-slideUp ${theme === 'dark' ? 'bg-[#1e293b] border-slate-700' : 'bg-white border-slate-200'}`}>
            <div className="px-6 py-3 border-b border-slate-500/10 flex items-center justify-between">
              <span className="text-xs font-bold uppercase tracking-wider">Tidligere utregninger</span>
              {history.length > 0 && (
                <button 
                  onClick={clearHistory}
                  className="flex items-center gap-1 text-xs text-rose-500 hover:text-rose-400 font-medium"
                >
                  <Trash2 size={12} />
                  Slett historikk
                </button>
              )}
            </div>
            
            <div className="max-h-48 overflow-y-auto p-4 space-y-2.5">
              {history.length === 0 ? (
                <div className="text-center py-6 text-xs opacity-50">
                  Ingen utregninger i historikken enda.
                </div>
              ) : (
                history.map((item) => (
                  <div 
                    key={item.id} 
                    onClick={() => {
                      setDisplay(item.res);
                      setEquation(item.eq + ' =');
                      setShowHistory(false);
                    }}
                    className={`p-2.5 rounded-xl cursor-pointer text-right transition-colors border ${theme === 'dark' ? 'hover:bg-slate-800 border-slate-700/50' : 'hover:bg-slate-100 border-slate-200'}`}
                  >
                    <div className="text-xs opacity-60 font-mono">{item.eq}</div>
                    <div className="text-base font-bold font-mono text-indigo-400">{item.res}</div>
                  </div>
                ))
              )}
            </div>
          </div>
        )}

      </div>
    </div>
  );
}

```
