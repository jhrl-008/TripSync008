# TripSplit008
import React, { useState, useMemo, useEffect } from 'react';
import {
  MapPin,
  Plus,
  Trash2,
  Edit3,
  Check,
  X,
  Users,
  Calendar,
  DollarSign,
  ArrowRight,
  ArrowUp,
  ArrowDown,
  Plane,
  Train,
  Car,
  Ship,
  Clock,
  Heart,
  Sparkles,
  Copy,
  CheckCircle2,
  Receipt,
  RefreshCw,
  UserPlus,
  Share2,
  Building2,
  Utensils,
  Ticket,
  Briefcase,
  Navigation,
  Activity,
  Wallet,
  Scale,
  AlertCircle,
  Send,
  Map as MapIcon,
  Timer,
  LogIn,
  LogOut,
  PauseCircle,
  Play,
  Compass as CompassRose
} from 'lucide-react';

// ============================================================================
// CONSTANTS & CURRENCY CONFIGURATION
// ============================================================================

const CURRENCIES = {
  USD: { symbol: '$', code: 'USD', name: 'US Dollar', rate: 1 },
  EUR: { symbol: '€', code: 'EUR', name: 'Euro', rate: 0.92 },
  GBP: { symbol: '£', code: 'GBP', name: 'British Pound', rate: 0.79 },
  INR: { symbol: '₹', code: 'INR', name: 'Indian Rupee', rate: 84.0 },
  JPY: { symbol: '¥', code: 'JPY', name: 'Japanese Yen', rate: 152.0 }
};

const TRANSPORT_MODES = {
  flight: {
    label: 'Flight',
    icon: Plane,
    color: 'text-sky-600 bg-sky-50 border-sky-200',
    stroke: '#0284c7',
    badgeBg: 'bg-sky-600'
  },
  train: {
    label: 'Bullet Train',
    icon: Train,
    color: 'text-indigo-600 bg-indigo-50 border-indigo-200',
    stroke: '#4f46e5',
    badgeBg: 'bg-indigo-600'
  },
  car: {
    label: 'Rental Car',
    icon: Car,
    color: 'text-amber-600 bg-amber-50 border-amber-200',
    stroke: '#d97706',
    badgeBg: 'bg-amber-600'
  },
  ferry: {
    label: 'Ferry',
    icon: Ship,
    color: 'text-teal-600 bg-teal-50 border-teal-200',
    stroke: '#0d9488',
    badgeBg: 'bg-teal-600'
  }
};

// ============================================================================
// DURATION PARSING & FORMATTING HELPERS (TRAVEL & HALT TIMINGS)
// ============================================================================

function parseDurationToMinutes(str) {
  if (!str) return 0;
  const text = String(str).toLowerCase();
  let totalMinutes = 0;
  const daysMatch = text.match(/(\d+)\s*d/);
  const hoursMatch = text.match(/(\d+)\s*h/);
  const minsMatch = text.match(/(\d+)\s*m/);

  if (daysMatch) totalMinutes += parseInt(daysMatch[1], 10) * 24 * 60;
  if (hoursMatch) totalMinutes += parseInt(hoursMatch[1], 10) * 60;
  if (minsMatch) totalMinutes += parseInt(minsMatch[1], 10);

  if (!daysMatch && !hoursMatch && !minsMatch) {
    const numeric = parseFloat(text);
    if (!isNaN(numeric)) totalMinutes += Math.round(numeric * 60);
  }
  return totalMinutes;
}

function formatMinutesCompact(totalMins) {
  if (!totalMins || totalMins <= 0) return '0m';
  const days = Math.floor(totalMins / (24 * 60));
  const remAfterDays = totalMins % (24 * 60);
  const hours = Math.floor(remAfterDays / 60);
  const mins = remAfterDays % 60;

  const parts = [];
  if (days > 0) parts.push(`${days}d`);
  if (hours > 0) parts.push(`${hours}h`);
  if (mins > 0) parts.push(`${mins}m`);
  return parts.join(' ');
}

function getDefaultMapCoords(index) {
  const presets = [
    { x: 76, y: 36 },
    { x: 63, y: 48 },
    { x: 42, y: 60 },
    { x: 31, y: 69 },
    { x: 20, y: 54 },
    { x: 52, y: 34 }
  ];
  return presets[index % presets.length];
}

// ... existing code ...
// ============================================================================
// REALISTIC DEMO TEMPLATES
// ============================================================================

const DEMO_TRIP_JAPAN = {
  title: 'Japan Autumn Expedition 2026',
  startDate: '2026-11-04',
  endDate: '2026-11-15',
  currency: 'USD',
  members: [
    { id: 'm1', name: 'Alex Rivera', initials: 'AR', color: 'bg-indigo-600', online: true, role: 'Trip Lead' },
    { id: 'm2', name: 'Sarah Chen', initials: 'SC', color: 'bg-emerald-600', online: true, role: 'Route Planner' },
    { id: 'm3', name: 'Marcus Vance', initials: 'MV', color: 'bg-amber-600', online: true, role: 'Foodie' },
    { id: 'm4', name: 'Priya Patel', initials: 'PP', color: 'bg-rose-600', online: false, role: 'Treasurer' }
  ],
  stops: [
    {
      id: 's1',
      city: 'Tokyo',
      region: 'Kanto',
      nights: 4,
      transportFromPrev: 'flight',
      distanceKm: 0,
      travelDuration: '0m',
      travelTime: 'Arrival Hub (NRT/HND)',
      arrivalTime: 'Day 1 • 02:30 PM',
      haltDuration: '92h 30m',
      departureTime: 'Day 5 • 11:00 AM',
      mapCoords: { x: 76, y: 38 },
      accommodation: 'Park Hotel Tokyo (Shiodome)',
      estimatedCost: 1450,
      notes: 'Base in Shiodome for easy Yamanote Line & Ginza access.',
      activities: [
        { id: 'a1', title: 'teamLab Planets & Toyosu Fish Market', time: 'Day 2 • 08:30 AM', votes: ['m1', 'm2', 'm3', 'm4'] },
        { id: 'a2', title: 'Shibuya Sky Sunset & Omoide Yokocho Izakaya', time: 'Day 2 • 05:00 PM', votes: ['m1', 'm3', 'm4'] },
        { id: 'a3', title: 'Senso-ji Temple & Kappabashi Knife Street', time: 'Day 3 • 09:30 AM', votes: ['m2', 'm4'] }
      ]
    },
    {
      id: 's2',
      city: 'Hakone',
      region: 'Kanagawa',
      nights: 2,
      transportFromPrev: 'train',
      distanceKm: 85,
      travelDuration: '1h 25m',
      travelTime: '1h 25m Romancecar',
      arrivalTime: 'Day 5 • 12:25 PM',
      haltDuration: '45h 35m',
      departureTime: 'Day 7 • 10:00 AM',
      mapCoords: { x: 64, y: 49 },
      accommodation: 'Gora Kadan Ryokan & Onsen',
      estimatedCost: 980,
      notes: 'Ship main luggage directly from Tokyo to Kyoto via Yamato Transport.',
      activities: [
        { id: 'a4', title: 'Hakone Open-Air Museum & Picasso Pavilion', time: 'Day 5 • 01:00 PM', votes: ['m1', 'm2', 'm4'] },
        { id: 'a5', title: 'Lake Ashi Pirate Sightseeing Cruise & Owakudani', time: 'Day 6 • 10:00 AM', votes: ['m1', 'm2', 'm3', 'm4'] }
      ]
    },
    {
      id: 's3',
      city: 'Kyoto',
      region: 'Kansai',
      nights: 3,
      transportFromPrev: 'train',
      distanceKm: 375,
      travelDuration: '2h 10m',
      travelTime: '2h 10m Shinkansen',
      arrivalTime: 'Day 7 • 12:10 PM',
      haltDuration: '71h 20m',
      departureTime: 'Day 10 • 11:30 AM',
      mapCoords: { x: 43, y: 60 },
      accommodation: 'The Celestine Kyoto Gion',
      estimatedCost: 1220,
      notes: 'Book Nishiki Market food tour and evening Gion walking route.',
      activities: [
        { id: 'a6', title: 'Fushimi Inari Sunrise Hike (Thousand Torii)', time: 'Day 8 • 06:30 AM', votes: ['m1', 'm2', 'm3'] },
        { id: 'a7', title: 'Arashiyama Bamboo Grove & Tenryu-ji Zen Garden', time: 'Day 9 • 08:00 AM', votes: ['m2', 'm3', 'm4'] },
        { id: 'a8', title: 'Pontocho Alley Kaiseki Dinner', time: 'Day 9 • 07:30 PM', votes: ['m1', 'm3', 'm4'] }
      ]
    },
    {
      id: 's4',
      city: 'Osaka',
      region: 'Kansai',
      nights: 2,
      transportFromPrev: 'train',
      distanceKm: 56,
      travelDuration: '28m',
      travelTime: '28m Special Rapid',
      arrivalTime: 'Day 10 • 11:58 AM',
      haltDuration: '51h 02m',
      departureTime: 'Day 12 • 03:00 PM',
      mapCoords: { x: 31, y: 69 },
      accommodation: 'Cross Hotel Osaka (Namba)',
      estimatedCost: 790,
      notes: 'Street food capital finale + easy KIX airport express departure.',
      activities: [
        { id: 'a9', title: 'Dotonbori Street Food Crawl (Takoyaki & Okonomiyaki)', time: 'Day 10 • 06:30 PM', votes: ['m1', 'm2', 'm3', 'm4'] },
        { id: 'a10', title: 'Osaka Castle Park & Kuromon Ichiba Market', time: 'Day 11 • 10:00 AM', votes: ['m1', 'm4'] }
      ]
    }
  ],
  expenses: [
// ... existing code ...
const EMPTY_TRIP_TEMPLATE = {
  title: 'New Collaborative Group Adventure',
  startDate: '2026-12-15',
  endDate: '2026-12-22',
  currency: 'USD',
  members: [
    { id: 'm1', name: 'You (Organizer)', initials: 'YO', color: 'bg-indigo-600', online: true, role: 'Trip Lead' },
    { id: 'm2', name: 'Sam Taylor', initials: 'ST', color: 'bg-emerald-600', online: true, role: 'Member' }
  ],
  stops: [
    {
      id: 's1',
      city: 'Lisbon',
      region: 'Portugal',
      nights: 3,
      transportFromPrev: 'flight',
      distanceKm: 0,
      travelDuration: '0m',
      travelTime: 'Arrival Hub',
      arrivalTime: 'Day 1 • 10:30 AM',
      haltDuration: '72h 00m',
      departureTime: 'Day 4 • 10:30 AM',
      mapCoords: { x: 30, y: 58 },
      accommodation: 'Baixa Boutique Hotel',
      estimatedCost: 600,
      notes: 'Explore Alfama and ride Tram 28.',
      activities: [
        { id: 'a1', title: 'Time Out Market Food Hall & Sunset Miradouro', time: 'Day 1 • 06:00 PM', votes: ['m1', 'm2'] }
      ]
    }
  ],
  expenses: [],
  activityLog: [
    { id: 'log1', user: 'You', text: 'created a fresh trip workspace', time: 'Just now' }
  ]
};

// ... existing code ...
export default function App() {
  // Core Trip State
  const [trip, setTrip] = useState(DEMO_TRIP_JAPAN);
  const [activeTab, setActiveTab] = useState('route'); // 'route' | 'expenses' | 'summary'
  const [selectedStopId, setSelectedStopId] = useState('s1');
  const [selectedLegStopId, setSelectedLegStopId] = useState('s2');
  const [hoveredStopId, setHoveredStopId] = useState(null);
  const [showRouteMap, setShowRouteMap] = useState(true);
  const [activeUserId, setActiveUserId] = useState('m1'); // Who "you" are voting/acting as

  // UI & Modal States
// ... existing code ...
  // Stop Creation / Editing State
  const [showStopModal, setShowStopModal] = useState(false);
  const [editingStop, setEditingStop] = useState(null);
  const [stopForm, setStopForm] = useState({
    city: '',
    region: '',
    nights: 2,
    transportFromPrev: 'train',
    distanceKm: 120,
    travelDuration: '1h 30m',
    travelTime: '1h 30m',
    arrivalTime: 'Day 1 • 10:30 AM',
    haltDuration: '48h 00m',
    departureTime: 'Day 3 • 10:30 AM',
    accommodation: '',
    estimatedCost: 500,
    notes: ''
  });

  // Activity Addition State
// ... existing code ...
  // Derived Metrics for Route, Travel Duration & Halt Timings
  const routeMetrics = useMemo(() => {
    const totalStops = trip.stops.length;
    const totalNights = trip.stops.reduce((acc, s) => acc + (Number(s.nights) || 0), 0);
    const totalDistance = trip.stops.reduce(
      (acc, s, idx) => acc + (idx === 0 ? 0 : Number(s.distanceKm) || 0),
      0
    );
    const estimatedItineraryBudget = trip.stops.reduce(
      (acc, s) => acc + (Number(s.estimatedCost) || 0),
      0
    );

    const totalTravelMinutes = trip.stops.reduce((acc, s, idx) => {
      if (idx === 0) return acc;
      return acc + parseDurationToMinutes(s.travelDuration || s.travelTime);
    }, 0);

    const totalHaltMinutes = trip.stops.reduce((acc, s) => {
      const parsed = parseDurationToMinutes(s.haltDuration);
      return acc + (parsed > 0 ? parsed : (Number(s.nights) || 0) * 24 * 60);
    }, 0);

    const totalTripMinutes = totalTravelMinutes + totalHaltMinutes;
    const transitSharePct =
      totalTripMinutes > 0 ? Math.min(100, Math.round((totalTravelMinutes / totalTripMinutes) * 100)) : 0;

    return {
      totalStops,
      totalNights,
      totalDistance,
      estimatedItineraryBudget,
      totalTravelMinutes,
      totalHaltMinutes,
      totalTravelFormatted: formatMinutesCompact(totalTravelMinutes),
      totalHaltFormatted: formatMinutesCompact(totalHaltMinutes),
      transitSharePct,
      haltSharePct: Math.max(0, 100 - transitSharePct)
    };
  }, [trip.stops]);

  // Derived Settlement Engine Output
// ... existing code ...
  // Active Stop Object
  const activeStop = useMemo(() => {
    return trip.stops.find((s) => s.id === selectedStopId) || trip.stops[0] || null;
  }, [trip.stops, selectedStopId]);

  const activeStopIndex = useMemo(() => {
    if (!activeStop) return -1;
    return trip.stops.findIndex((s) => s.id === activeStop.id);
  }, [trip.stops, activeStop]);

  // Active Transit Leg Object (to reach selected leg stop)
  const activeLegStop = useMemo(() => {
    const found = trip.stops.find((s, idx) => idx > 0 && s.id === selectedLegStopId);
    if (found) return found;
    return trip.stops.length > 1 ? trip.stops[1] : null;
  }, [trip.stops, selectedLegStopId]);

  // ============================================================================
  // HANDLERS: COLLABORATORS & HEADER
// ... existing code ...
  const openAddStopModal = () => {
    setEditingStop(null);
    const nextDay = routeMetrics.totalNights + 1;
    setStopForm({
      city: '',
      region: '',
      nights: 2,
      transportFromPrev: 'train',
      distanceKm: 140,
      travelDuration: '1h 45m',
      travelTime: '1h 45m Express',
      arrivalTime: `Day ${nextDay} • 11:30 AM`,
      haltDuration: '47h 00m',
      departureTime: `Day ${nextDay + 2} • 10:30 AM`,
      accommodation: '',
      estimatedCost: 550,
      notes: ''
    });
    setShowStopModal(true);
  };

  const openEditStopModal = (stop) => {
    setEditingStop(stop);
    setStopForm({
      city: stop.city,
      region: stop.region || '',
      nights: stop.nights,
      transportFromPrev: stop.transportFromPrev || 'train',
      distanceKm: stop.distanceKm || 0,
      travelDuration: stop.travelDuration || stop.travelTime || '1h 30m',
      travelTime: stop.travelTime || stop.travelDuration || '1h 30m',
      arrivalTime: stop.arrivalTime || 'Day 1 • 10:30 AM',
      haltDuration: stop.haltDuration || `${(Number(stop.nights) || 1) * 24}h 00m`,
      departureTime: stop.departureTime || 'Day 3 • 10:30 AM',
      accommodation: stop.accommodation || '',
      estimatedCost: stop.estimatedCost || 0,
      notes: stop.notes || ''
    });
    setShowStopModal(true);
  };

  const handleSaveStop = (e) => {
    e.preventDefault();
    if (!stopForm.city.trim()) return;
    const actor = trip.members.find((m) => m.id === activeUserId) || trip.members[0];
    const cleanTravelDuration = stopForm.travelDuration.trim() || '1h 30m';

    if (editingStop) {
      setTrip((prev) => ({
        ...prev,
        stops: prev.stops.map((s) =>
          s.id === editingStop.id
            ? {
                ...s,
                ...stopForm,
                travelDuration: cleanTravelDuration,
                travelTime: stopForm.travelTime.trim() || cleanTravelDuration,
                nights: Math.max(0, Number(stopForm.nights) || 0),
                distanceKm: Math.max(0, Number(stopForm.distanceKm) || 0),
                estimatedCost: Math.max(0, Number(stopForm.estimatedCost) || 0)
              }
            : s
        )
      }));
      pushActivity(actor.name, `updated stop & halt timings for ${stopForm.city}`);
      triggerToast(`Updated ${stopForm.city} timings & route`);
    } else {
      const newStop = {
        id: `s-${Date.now()}`,
        ...stopForm,
        travelDuration: cleanTravelDuration,
        travelTime: stopForm.travelTime.trim() || cleanTravelDuration,
        mapCoords: getDefaultMapCoords(trip.stops.length),
        nights: Math.max(0, Number(stopForm.nights) || 0),
        distanceKm: Math.max(0, Number(stopForm.distanceKm) || 0),
        estimatedCost: Math.max(0, Number(stopForm.estimatedCost) || 0),
        activities: []
      };
      setTrip((prev) => ({
        ...prev,
        stops: [...prev.stops, newStop]
      }));
      setSelectedStopId(newStop.id);
      setSelectedLegStopId(newStop.id);
      pushActivity(actor.name, `added ${newStop.city} (${cleanTravelDuration} transit) to route`);
      triggerToast(`Added ${newStop.city} to route`);
    }
    setShowStopModal(false);
  };

  const handleSelectStopAndLeg = (stop, idx) => {
    setSelectedStopId(stop.id);
    if (idx > 0) {
      setSelectedLegStopId(stop.id);
    } else if (trip.stops.length > 1) {
      setSelectedLegStopId(trip.stops[1].id);
    }
  };

  const handleMoveStop = (index, direction) => {
// ... existing code ...
        {/* ==================================================================== */}
        {/* TAB 1: MULTI-STOP ROUTE PLANNER & INTERACTIVE ITINERARY              */}
        {/* ==================================================================== */}
        {activeTab === 'route' && (
          <div className="space-y-6">
            {/* Top Route KPI Strip (Includes Cumulative Transit Time & Halt Time) */}
            <div className="grid grid-cols-2 lg:grid-cols-5 gap-3.5">
              <div className="bg-white p-4 rounded-2xl border border-slate-200 shadow-2xs flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center shrink-0">
                  <MapPin className="w-5 h-5" />
                </div>
                <div className="min-w-0">
                  <p className="text-[11px] font-medium text-slate-500">Destinations</p>
                  <p className="text-lg font-bold text-slate-900 truncate">
                    {routeMetrics.totalStops} Stops • {routeMetrics.totalNights}n
                  </p>
                </div>
              </div>

              <div className="bg-white p-4 rounded-2xl border border-slate-200 shadow-2xs flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center shrink-0">
                  <Navigation className="w-5 h-5" />
                </div>
                <div className="min-w-0">
                  <p className="text-[11px] font-medium text-slate-500">Total Distance</p>
                  <p className="text-lg font-bold text-slate-900 truncate">
                    {routeMetrics.totalDistance.toLocaleString()} km
                  </p>
                </div>
              </div>

              <div className="bg-white p-4 rounded-2xl border border-slate-200 shadow-2xs flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0">
                  <Timer className="w-5 h-5" />
                </div>
                <div className="min-w-0">
                  <p className="text-[11px] font-medium text-slate-500">Total Transit Time</p>
                  <p className="text-lg font-bold text-slate-900 truncate">
                    {routeMetrics.totalTravelFormatted}
                  </p>
                </div>
              </div>

              <div className="bg-white p-4 rounded-2xl border border-slate-200 shadow-2xs flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-violet-50 text-violet-600 flex items-center justify-center shrink-0">
                  <PauseCircle className="w-5 h-5" />
                </div>
                <div className="min-w-0">
                  <p className="text-[11px] font-medium text-slate-500">Total Halt / Stay</p>
                  <p className="text-lg font-bold text-slate-900 truncate">
                    {routeMetrics.totalHaltFormatted}
                  </p>
                </div>
              </div>

              <div className="col-span-2 lg:col-span-1 bg-white p-4 rounded-2xl border border-slate-200 shadow-2xs flex items-center gap-3">
                <div className="w-10 h-10 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                  <DollarSign className="w-5 h-5" />
                </div>
                <div className="min-w-0">
                  <p className="text-[11px] font-medium text-slate-500">Est. Budget</p>
                  <p className="text-lg font-bold text-slate-900 truncate">
                    {formatMoney(routeMetrics.estimatedItineraryBudget)}
                  </p>
                </div>
              </div>
            </div>

            {/* ================================================================ */}
            {/* INTERACTIVE ROUTE PREVIEW MAP & TRANSIT / HALT TIMINGS PANEL     */}
            {/* ================================================================ */}
            <div className="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
              <div className="px-5 py-4 border-b border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                  <div className="flex items-center gap-2">
                    <MapIcon className="w-4 h-4 text-indigo-600" />
                    <h2 className="text-base font-bold text-slate-900">
                      Interactive Route Preview Map & Halt Schedule
                    </h2>
                  </div>
                  <p className="text-xs text-slate-500 mt-0.5">
                    Click any map pin or transit leg to inspect travel time to reach there and exact halt timings
                  </p>
                </div>

                <div className="flex items-center gap-2">
                  {/* Transit vs Halt Ratio Pill */}
                  <div className="hidden md:flex items-center gap-2 bg-slate-100 px-3 py-1.5 rounded-xl text-[11px] font-semibold text-slate-700">
                    <span className="text-amber-700">Transit {routeMetrics.transitSharePct}%</span>
                    <div className="w-16 h-2 bg-violet-200 rounded-full overflow-hidden">
                      <div
                        className="h-full bg-amber-500"
                        style={{ width: `${routeMetrics.transitSharePct}%` }}
                      />
                    </div>
                    <span className="text-violet-700">Halt {routeMetrics.haltSharePct}%</span>
                  </div>

                  <button
                    onClick={() => setShowRouteMap(!showRouteMap)}
                    className="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 transition-colors"
                  >
                    <MapIcon className="w-3.5 h-3.5" />
                    <span>{showRouteMap ? 'Hide Map' : 'Show Map'}</span>
                  </button>

                  <button
                    onClick={openAddStopModal}
                    className="inline-flex items-center gap-1.5 px-3.5 py-2 bg-indigo-600 text-white text-xs font-semibold rounded-xl hover:bg-indigo-700 shadow-xs transition-colors"
                  >
                    <Plus className="w-4 h-4" />
                    <span>Add Stop</span>
                  </button>
                </div>
              </div>

              {showRouteMap && (
                <div className="grid grid-cols-1 lg:grid-cols-12">
                  {/* Left 7 Cols: Stylized Geographic & Schematic SVG Route Map */}
                  <div className="lg:col-span-7 relative bg-gradient-to-br from-slate-900 via-slate-900 to-indigo-950 p-4 sm:p-5 min-h-[340px] flex flex-col justify-between overflow-hidden">
                    {/* Subtle Topographic / Coordinate Grid Overlay */}
                    <div className="relative z-10 flex items-center justify-between text-[11px] text-slate-300">
                      <div className="flex flex-wrap items-center gap-2">
                        <span className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-white/10 border border-white/10 font-semibold text-white">
                          <CompassRose className="w-3.5 h-3.5 text-indigo-400" />
                          <span>Live Corridor Preview</span>
                        </span>
                        {Object.entries(TRANSPORT_MODES).map(([key, mode]) => (
                          <span
                            key={key}
                            className="hidden sm:inline-flex items-center gap-1.5 px-2 py-0.5 rounded bg-white/5 text-slate-300"
                          >
                            <span
                              className="w-2 h-2 rounded-full"
                              style={{ backgroundColor: mode.stroke }}
                            />
                            {mode.label}
                          </span>
                        ))}
                      </div>
                      <span className="font-mono text-indigo-300">
                        {routeMetrics.totalDistance} km • {routeMetrics.totalTravelFormatted}
                      </span>
                    </div>

                    {/* Interactive SVG Route Canvas */}
                    <div className="relative w-full h-[250px] sm:h-[270px] my-2 select-none">
                      <svg
                        viewBox="0 0 100 100"
                        preserveAspectRatio="none"
                        className="w-full h-full overflow-visible"
                      >
                        <defs>
                          <pattern
                            id="routeGrid"
                            width="10"
                            height="10"
                            patternUnits="userSpaceOnUse"
                          >
                            <path
                              d="M 10 0 L 0 0 0 10"
                              fill="none"
                              stroke="rgba(148, 163, 184, 0.12)"
                              strokeWidth="0.3"
                            />
                          </pattern>
                          <radialGradient id="terrainGlow" cx="55%" cy="52%" r="50%">
                            <stop offset="0%" stopColor="rgba(99, 102, 241, 0.22)" />
                            <stop offset="100%" stopColor="rgba(15, 23, 42, 0)" />
                          </radialGradient>
                        </defs>

                        {/* Grid & Stylized Landmass Contour */}
                        <rect x="0" y="0" width="100" height="100" fill="url(#routeGrid)" />
                        <ellipse cx="55" cy="52" rx="42" ry="30" fill="url(#terrainGlow)" />
                        <path
                          d="M 14,74 Q 28,62 39,55 T 66,42 T 86,24 L 91,34 Q 75,54 58,64 T 24,82 Z"
                          fill="rgba(30, 41, 59, 0.75)"
                          stroke="rgba(99, 102, 241, 0.28)"
                          strokeWidth="0.5"
                        />

                        {/* Route Legs (Curved Bezier Paths between consecutive stops) */}
                        {trip.stops.map((stop, idx) => {
                          if (idx === 0) return null;
                          const prev = trip.stops[idx - 1];
                          const p1 = prev.mapCoords || getDefaultMapCoords(idx - 1);
                          const p2 = stop.mapCoords || getDefaultMapCoords(idx);
                          const midX = (p1.x + p2.x) / 2;
                          const midY = (p1.y + p2.y) / 2 - 7;
                          const modeInfo =
                            TRANSPORT_MODES[stop.transportFromPrev] || TRANSPORT_MODES.train;
                          const isLegActive =
                            activeLegStop?.id === stop.id || activeStop?.id === stop.id;
                          const pathD = `M ${p1.x} ${p1.y} Q ${midX} ${midY} ${p2.x} ${p2.y}`;

                          return (
                            <g
                              key={`leg-${stop.id}`}
                              onClick={() => {
                                setSelectedLegStopId(stop.id);
                                setSelectedStopId(stop.id);
                              }}
                              className="cursor-pointer group"
                            >
                              {/* Outer Glow for Active Leg */}
                              {isLegActive && (
                                <path
                                  d={pathD}
                                  fill="none"
                                  stroke={modeInfo.stroke}
                                  strokeWidth="2.4"
                                  strokeOpacity="0.35"
                                  strokeLinecap="round"
                                />
                              )}
                              {/* Main Route Curve */}
                              <path
                                d={pathD}
                                fill="none"
                                stroke={isLegActive ? '#38bdf8' : modeInfo.stroke}
                                strokeWidth={isLegActive ? '1.2' : '0.85'}
                                strokeDasharray={stop.transportFromPrev === 'flight' ? '2 1.5' : 'none'}
                                strokeLinecap="round"
                              />
                              {/* Animated Transit Pulse Marker */}
                              <circle r={isLegActive ? '1.3' : '0.9'} fill="#f8fafc">
                                <animateMotion
                                  dur={isLegActive ? '2.4s' : '4.2s'}
                                  repeatCount="indefinite"
                                  path={pathD}
                                />
                              </circle>
                            </g>
                          );
                        })}
                      </svg>

                      {/* HTML Overlay Badges for Leg Travel Times & Interactive Stop Pins */}
                      {trip.stops.map((stop, idx) => {
                        const coords = stop.mapCoords || getDefaultMapCoords(idx);
                        const prev = idx > 0 ? trip.stops[idx - 1] : null;
                        const prevCoords = prev
                          ? prev.mapCoords || getDefaultMapCoords(idx - 1)
                          : null;
                        const isSelected = activeStop?.id === stop.id;
                        const isHovered = hoveredStopId === stop.id;
                        const isLegSelected = activeLegStop?.id === stop.id;

                        return (
                          <React.Fragment key={`overlay-${stop.id}`}>
                            {/* Midpoint Travel Time Pill on Leg */}
                            {prevCoords && (
                              <button
                                type="button"
                                onClick={() => {
                                  setSelectedLegStopId(stop.id);
                                  setSelectedStopId(stop.id);
                                }}
                                style={{
                                  left: `${(prevCoords.x + coords.x) / 2}%`,
                                  top: `${(prevCoords.y + coords.y) / 2 - 5}%`
                                }}
                                className={`-translate-x-1/2 -translate-y-1/2 absolute z-10 px-2 py-0.5 rounded-full text-[10px] font-bold border shadow-md transition-all whitespace-nowrap ${
                                  isLegSelected
                                    ? 'bg-sky-400 text-slate-950 border-white scale-110'
                                    : 'bg-slate-800/95 text-slate-200 border-slate-600 hover:border-sky-400'
                                }`}
                                title={`Transit from ${prev.city} to ${stop.city}: ${
                                  stop.travelDuration || stop.travelTime
                                } (${stop.distanceKm} km)`}
                              >
                                ⏱ {stop.travelDuration || stop.travelTime}
                              </button>
                            )}

                            {/* Interactive Destination Pin */}
                            <div
                              style={{ left: `${coords.x}%`, top: `${coords.y}%` }}
                              className="absolute -translate-x-1/2 -translate-y-1/2 z-20"
                              onMouseEnter={() => setHoveredStopId(stop.id)}
                              onMouseLeave={() => setHoveredStopId(null)}
                            >
                              <button
                                type="button"
                                onClick={() => handleSelectStopAndLeg(stop, idx)}
                                className={`group relative flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-bold shadow-lg border-2 transition-all ${
                                  isSelected
                                    ? 'bg-indigo-600 text-white border-white scale-110 ring-4 ring-indigo-500/40'
                                    : 'bg-white text-slate-900 border-slate-800 hover:scale-105'
                                }`}
                              >
                                <span
                                  className={`w-4 h-4 rounded-full text-[10px] flex items-center justify-center ${
                                    isSelected
                                      ? 'bg-white text-indigo-700'
                                      : 'bg-indigo-600 text-white'
                                  }`}
                                >
                                  {idx + 1}
                                </span>
                                <span>{stop.city}</span>
                              </button>

                              {/* Hover / Active Micro-Tooltip with Halt Timings */}
                              {(isHovered || isSelected) && (
                                <div className="mt-1.5 px-2.5 py-1.5 rounded-xl bg-slate-950/95 text-white border border-white/15 shadow-xl text-[10px] whitespace-nowrap pointer-events-none">
                                  <div className="font-bold text-indigo-300">
                                    Halt: {stop.haltDuration || `${stop.nights} Nights`}
                                  </div>
                                  <div className="text-slate-300">
                                    In: {stop.arrivalTime || 'TBD'}
                                  </div>
                                  <div className="text-slate-300">
                                    Out: {stop.departureTime || 'TBD'}
                                  </div>
                                </div>
                              )}
                            </div>
                          </React.Fragment>
                        );
                      })}
                    </div>

                    {/* Map Footer Quick Selector Strip */}
                    <div className="relative z-10 flex items-center justify-between gap-2 pt-2 border-t border-white/10 text-[11px] text-slate-300 overflow-x-auto">
                      <span className="text-slate-400 shrink-0">Jump to Stop:</span>
                      <div className="flex items-center gap-1.5">
                        {trip.stops.map((s, idx) => (
                          <button
                            key={s.id}
                            onClick={() => handleSelectStopAndLeg(s, idx)}
                            className={`px-2.5 py-1 rounded-lg font-semibold transition-colors whitespace-nowrap ${
                              activeStop?.id === s.id
                                ? 'bg-indigo-600 text-white'
                                : 'bg-white/10 text-slate-200 hover:bg-white/20'
                            }`}
                          >
                            {idx + 1}. {s.city}
                          </button>
                        ))}
                      </div>
                    </div>
                  </div>

                  {/* Right 5 Cols: Selected Leg Transit Time & Selected Stop Halt Breakdown */}
                  <div className="lg:col-span-5 p-5 bg-slate-50/70 border-t lg:border-t-0 lg:border-l border-slate-200 flex flex-col justify-between space-y-4">
                    {/* Selected Leg Travel Telemetry */}
                    {activeLegStop ? (
                      (() => {
                        const legIdx = trip.stops.findIndex((s) => s.id === activeLegStop.id);
                        const originStop = legIdx > 0 ? trip.stops[legIdx - 1] : null;
                        const modeInfo =
                          TRANSPORT_MODES[activeLegStop.transportFromPrev] || TRANSPORT_MODES.train;
                        const ModeIcon = modeInfo.icon;

                        return (
                          <div className="bg-white p-4 rounded-xl border border-slate-200 shadow-2xs">
                            <div className="flex items-center justify-between mb-2">
                              <span className="text-[11px] font-bold uppercase tracking-wider text-sky-700 flex items-center gap-1.5">
                                <Play className="w-3 h-3 fill-sky-600" />
                                <span>Transit Leg Telemetry</span>
                              </span>
                              <button
                                onClick={() => openEditStopModal(activeLegStop)}
                                className="text-[11px] font-semibold text-indigo-600 hover:underline"
                              >
                                Edit Leg
                              </button>
                            </div>

                            <div className="flex items-center justify-between gap-2 text-sm font-bold text-slate-900">
                              <span className="truncate">{originStop?.city || 'Origin'}</span>
                              <div className="flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-sky-50 text-sky-700 border border-sky-200 text-xs shrink-0">
                                <ModeIcon className="w-3.5 h-3.5" />
                                <span>{modeInfo.label}</span>
                              </div>
                              <span className="truncate">{activeLegStop.city}</span>
                            </div>

                            <div className="grid grid-cols-2 gap-2.5 mt-3 pt-3 border-t border-slate-100 text-xs">
                              <div className="bg-slate-50 p-2.5 rounded-lg">
                                <p className="text-[11px] text-slate-500">Time to Reach</p>
                                <p className="font-bold text-slate-900 text-sm">
                                  {activeLegStop.travelDuration || activeLegStop.travelTime}
                                </p>
                              </div>
                              <div className="bg-slate-50 p-2.5 rounded-lg">
                                <p className="text-[11px] text-slate-500">Leg Distance</p>
                                <p className="font-bold text-slate-900 text-sm">
                                  {activeLegStop.distanceKm} km
                                </p>
                              </div>
                            </div>
                          </div>
                        );
                      })()
                    ) : (
                      <div className="bg-white p-4 rounded-xl border border-slate-200 text-xs text-slate-500">
                        Add a second destination stop to view transit leg durations and distances.
                      </div>
                    )}

                    {/* Selected Stop Halt Timings Card */}
                    {activeStop && (
                      <div className="bg-white p-4 rounded-xl border border-indigo-200 shadow-2xs">
                        <div className="flex items-center justify-between mb-2.5">
                          <span className="text-[11px] font-bold uppercase tracking-wider text-indigo-700 flex items-center gap-1.5">
                            <PauseCircle className="w-3.5 h-3.5" />
                            <span>Halt Window • {activeStop.city}</span>
                          </span>
                          <span className="px-2 py-0.5 rounded-md bg-indigo-50 text-indigo-700 text-xs font-bold">
                            {activeStop.haltDuration || `${activeStop.nights} Nights`}
                          </span>
                        </div>

                        <div className="space-y-2 text-xs">
                          <div className="flex items-center justify-between p-2 rounded-lg bg-emerald-50/70 border border-emerald-200/70">
                            <span className="inline-flex items-center gap-1.5 font-semibold text-emerald-900">
                              <LogIn className="w-3.5 h-3.5 text-emerald-600" />
                              <span>Arrival Time</span>
                            </span>
                            <span className="font-bold text-emerald-950">
                              {activeStop.arrivalTime || 'Not set'}
                            </span>
                          </div>

                          <div className="flex items-center justify-between p-2 rounded-lg bg-violet-50/70 border border-violet-200/70">
                            <span className="inline-flex items-center gap-1.5 font-semibold text-violet-900">
                              <Clock className="w-3.5 h-3.5 text-violet-600" />
                              <span>Halt / Layover Duration</span>
                            </span>
                            <span className="font-bold text-violet-950">
                              {activeStop.haltDuration || `${activeStop.nights} Nights`} ({activeStop.nights}n)
                            </span>
                          </div>

                          <div className="flex items-center justify-between p-2 rounded-lg bg-amber-50/70 border border-amber-200/70">
                            <span className="inline-flex items-center gap-1.5 font-semibold text-amber-900">
                              <LogOut className="w-3.5 h-3.5 text-amber-600" />
                              <span>Departure Time</span>
                            </span>
                            <span className="font-bold text-amber-950">
                              {activeStop.departureTime || 'Not set'}
                            </span>
                          </div>
                        </div>

                        <button
                          onClick={() => openEditStopModal(activeStop)}
                          className="mt-3 w-full py-2 px-3 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold flex items-center justify-center gap-1.5 transition-colors"
                        >
                          <Edit3 className="w-3.5 h-3.5" />
                          <span>Adjust Arrival, Halt & Departure Timings</span>
                        </button>
                      </div>
                    )}
                  </div>
                </div>
              )}
            </div>

            {/* Interactive Visual Node-Based Route Canvas */}
            <div className="bg-white rounded-2xl border border-slate-200 shadow-2xs p-5">
              <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
                <div>
                  <h2 className="text-base font-bold text-slate-900 flex items-center gap-2">
                    <span>Sequential Stop-by-Stop Timeline</span>
                    <span className="text-xs font-medium text-slate-500 bg-slate-100 px-2 py-0.5 rounded-md">
                      Travel legs & halt windows
                    </span>
                  </h2>
                </div>
                <button
                  onClick={openAddStopModal}
                  className="inline-flex items-center gap-1.5 px-3.5 py-2 bg-indigo-600 text-white text-xs font-semibold rounded-xl hover:bg-indigo-700 shadow-xs transition-colors self-start sm:self-auto"
                >
                  <Plus className="w-4 h-4" />
                  <span>Add Destination Stop</span>
                </button>
              </div>

              {/* Horizontal Scrollable Node Pipeline with SVG Connectors */}
              {trip.stops.length === 0 ? (
                <div className="text-center py-10 border-2 border-dashed border-slate-200 rounded-xl">
                  <MapPin className="w-8 h-8 text-slate-400 mx-auto mb-2" />
                  <p className="text-sm font-medium text-slate-600">No stops in this route yet.</p>
                  <button
                    onClick={openAddStopModal}
                    className="mt-3 px-4 py-2 bg-indigo-600 text-white text-xs font-semibold rounded-lg"
                  >
                    + Add First Stop
                  </button>
                </div>
              ) : (
                <div className="overflow-x-auto pb-3">
                  <div className="flex items-stretch gap-2 min-w-max">
                    {trip.stops.map((stop, idx) => {
                      const isSelected = activeStop?.id === stop.id;
                      const modeInfo =
                        TRANSPORT_MODES[stop.transportFromPrev] || TRANSPORT_MODES.train;
                      const ModeIcon = modeInfo.icon;

                      return (
                        <React.Fragment key={stop.id}>
                          {/* Connector Leg (for stops after the first) */}
                          {idx > 0 && (
                            <div
                              onClick={() => handleSelectStopAndLeg(stop, idx)}
                              className="flex flex-col items-center justify-center px-1.5 min-w-[145px] cursor-pointer group"
                              title="Click to inspect transit leg"
                            >
                              <div
                                className={`inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-semibold border ${modeInfo.color} mb-1.5 group-hover:scale-105 transition-transform`}
                              >
                                <ModeIcon className="w-3 h-3" />
                                <span>{modeInfo.label}</span>
                              </div>
                              {/* SVG Animated Path Connector */}
                              <svg className="w-full h-4 overflow-visible" viewBox="0 0 100 16">
                                <line
                                  x1="0"
                                  y1="8"
                                  x2="92"
                                  y2="8"
                                  stroke="#94a3b8"
                                  strokeWidth="2"
                                  strokeDasharray="4 4"
                                />
                                <polygon points="92,4 100,8 92,12" fill="#6366f1" />
                              </svg>
                              <span className="text-[11px] font-bold text-slate-700 mt-1">
                                ⏱ {stop.travelDuration || stop.travelTime} · {stop.distanceKm} km
                              </span>
                            </div>
                          )}

                          {/* Destination Node Card */}
                          <div
                            onClick={() => handleSelectStopAndLeg(stop, idx)}
                            className={`w-64 rounded-2xl p-4 border-2 transition-all cursor-pointer flex flex-col justify-between ${
                              isSelected
                                ? 'border-indigo-600 bg-indigo-50/40 shadow-md'
                                : 'border-slate-200 bg-white hover:border-indigo-300 hover:shadow-xs'
                            }`}
                          >
                            <div>
                              <div className="flex items-center justify-between gap-2 mb-2">
                                <span
                                  className={`w-6 h-6 rounded-full text-xs font-bold flex items-center justify-center ${
                                    isSelected
                                      ? 'bg-indigo-600 text-white'
                                      : 'bg-slate-800 text-white'
                                  }`}
                                >
                                  {idx + 1}
                                </span>

                                {/* Reorder & Edit Controls */}
                                <div
                                  className="flex items-center gap-0.5"
                                  onClick={(e) => e.stopPropagation()}
                                >
                                  <button
                                    onClick={() => handleMoveStop(idx, -1)}
                                    disabled={idx === 0}
                                    className="p-1 text-slate-400 hover:text-slate-700 disabled:opacity-30"
                                    title="Move Earlier"
                                  >
                                    <ArrowUp className="w-3.5 h-3.5 -rotate-90" />
                                  </button>
                                  <button
                                    onClick={() => handleMoveStop(idx, 1)}
                                    disabled={idx === trip.stops.length - 1}
                                    className="p-1 text-slate-400 hover:text-slate-700 disabled:opacity-30"
                                    title="Move Later"
                                  >
                                    <ArrowDown className="w-3.5 h-3.5 -rotate-90" />
                                  </button>
                                  <button
                                    onClick={() => openEditStopModal(stop)}
                                    className="p-1 text-slate-400 hover:text-indigo-600"
                                    title="Edit Stop & Timings"
                                  >
                                    <Edit3 className="w-3.5 h-3.5" />
                                  </button>
                                  <button
                                    onClick={() => handleDeleteStop(stop.id)}
                                    className="p-1 text-slate-400 hover:text-rose-600"
                                    title="Delete Stop"
                                  >
                                    <Trash2 className="w-3.5 h-3.5" />
                                  </button>
                                </div>
                              </div>

                              <h3 className="text-base font-bold text-slate-900 truncate">
                                {stop.city}
                              </h3>
                              <p className="text-xs text-slate-500 truncate">
                                {stop.region || 'Destination'} •{' '}
                                <strong className="text-slate-700">{stop.nights} nights</strong>
                              </p>

                              {/* Halt Timings Pill Strip */}
                              <div className="mt-2.5 p-2 rounded-xl bg-slate-100/90 border border-slate-200/80 space-y-1 text-[11px]">
                                <div className="flex items-center justify-between text-slate-700">
                                  <span className="text-slate-500">Arrives:</span>
                                  <span className="font-semibold">{stop.arrivalTime || 'TBD'}</span>
                                </div>
                                <div className="flex items-center justify-between text-indigo-700 font-bold">
                                  <span>Halt:</span>
                                  <span>{stop.haltDuration || `${stop.nights} Nights`}</span>
                                </div>
                                <div className="flex items-center justify-between text-slate-700">
                                  <span className="text-slate-500">Departs:</span>
                                  <span className="font-semibold">{stop.departureTime || 'TBD'}</span>
                                </div>
                              </div>
                            </div>

                            <div className="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between text-xs">
                              <span className="text-slate-500 truncate max-w-[130px]">
                                {stop.activities.length} pinned spots
                              </span>
                              <span className="font-semibold text-slate-800">
                                {formatMoney(stop.estimatedCost)}
                              </span>
                            </div>
                          </div>
                        </React.Fragment>
                      );
                    })}
                  </div>
                </div>
              )}
            </div>

            {/* Split View: Selected Stop Detailed Itinerary & Collaborative Feed */}
            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
              {/* Left 2 Columns: Active Stop Details & Upvotable Activities */}
              <div className="lg:col-span-2 bg-white rounded-2xl border border-slate-200 shadow-2xs p-6">
                {activeStop ? (
                  <div>
                    <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-slate-100">
                      <div>
                        <div className="flex items-center gap-2 flex-wrap">
                          <span className="px-2.5 py-0.5 rounded-md bg-indigo-100 text-indigo-700 text-xs font-bold">
                            Stop #{activeStopIndex + 1}
                          </span>
                          <h2 className="text-xl font-bold text-slate-900">{activeStop.city}</h2>
                          <span className="text-sm text-slate-500">({activeStop.nights} Nights)</span>
                        </div>
                        <p className="text-xs text-slate-500 mt-1 flex flex-wrap items-center gap-1.5">
                          <Building2 className="w-3.5 h-3.5 text-slate-400" />
                          <span>
                            Stay:{' '}
                            <strong className="text-slate-700">
                              {activeStop.accommodation || 'TBD'}
                            </strong>
                          </span>
                          <span>•</span>
                          <span>Est. Budget: {formatMoney(activeStop.estimatedCost)}</span>
                        </p>

                        {/* Explicit Arrival / Halt / Departure Badges */}
                        <div className="flex flex-wrap items-center gap-2 mt-2.5 text-[11px]">
                          <span className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-800 border border-emerald-200 font-semibold">
                            <LogIn className="w-3 h-3" />
                            Arrives: {activeStop.arrivalTime || 'TBD'}
                          </span>
                          <span className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-violet-50 text-violet-800 border border-violet-200 font-bold">
                            <PauseCircle className="w-3 h-3" />
                            Halt: {activeStop.haltDuration || `${activeStop.nights} Nights`}
                          </span>
                          <span className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-amber-50 text-amber-800 border border-amber-200 font-semibold">
                            <LogOut className="w-3 h-3" />
                            Departs: {activeStop.departureTime || 'TBD'}
                          </span>
                          {activeStopIndex > 0 && (
                            <span className="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg bg-sky-50 text-sky-800 border border-sky-200 font-semibold">
                              <Timer className="w-3 h-3" />
                              Travel in: {activeStop.travelDuration || activeStop.travelTime} ({activeStop.distanceKm} km)
                            </span>
                          )}
                        </div>
                      </div>

                      <button
                        onClick={() => openEditStopModal(activeStop)}
                        className="inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg self-start shrink-0"
                      >
                        <Edit3 className="w-3.5 h-3.5" />
                        <span>Edit Stop & Timings</span>
                      </button>
                    </div>
// ... existing code ...
      {/* ====================================================================== */}
      {/* MODAL: ADD / EDIT ROUTE STOP (WITH TRANSIT & HALT TIMINGS)             */}
      {/* ====================================================================== */}
      {showStopModal && (
        <div className="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
          <div className="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl border border-slate-200 max-h-[92vh] overflow-y-auto">
            <div className="flex items-center justify-between pb-3 border-b border-slate-100">
              <h3 className="text-lg font-bold text-slate-900">
                {editingStop ? `Edit Stop & Timings: ${editingStop.city}` : 'Add Destination Stop'}
              </h3>
              <button
                onClick={() => setShowStopModal(false)}
                className="p-1 text-slate-400 hover:text-slate-700 rounded-lg"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <form onSubmit={handleSaveStop} className="mt-4 space-y-4 text-xs">
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label className="block font-semibold text-slate-700 mb-1">City / Stop Name *</label>
                  <input
                    type="text"
                    required
                    placeholder="e.g., Kyoto"
                    value={stopForm.city}
                    onChange={(e) => setStopForm({ ...stopForm, city: e.target.value })}
                    className="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                  />
                </div>
                <div>
                  <label className="block font-semibold text-slate-700 mb-1">Region / Country</label>
                  <input
                    type="text"
                    placeholder="e.g., Kansai"
                    value={stopForm.region}
                    onChange={(e) => setStopForm({ ...stopForm, region: e.target.value })}
                    className="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                  />
                </div>
              </div>

              {/* Transit to Reach This Stop */}
              <div className="p-3 rounded-xl bg-sky-50/70 border border-sky-200/80 space-y-3">
                <p className="font-bold text-sky-900 flex items-center gap-1.5">
                  <Timer className="w-3.5 h-3.5 text-sky-600" />
                  <span>Transit Leg to Reach Stop</span>
                </p>
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                  <div>
                    <label className="block font-semibold text-slate-700 mb-1">Transit Mode</label>
                    <select
                      value={stopForm.transportFromPrev}
                      onChange={(e) =>
                        setStopForm({ ...stopForm, transportFromPrev: e.target.value })
                      }
                      className="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                    >
                      {Object.entries(TRANSPORT_MODES).map(([key, val]) => (
                        <option key={key} value={key}>
                          {val.label}
                        </option>
                      ))}
                    </select>
                  </div>
                  <div>
                    <label className="block font-semibold text-slate-700 mb-1">
                      Time to Reach
                    </label>
                    <input
                      type="text"
                      placeholder="e.g., 2h 15m"
                      value={stopForm.travelDuration}
                      onChange={(e) =>
                        setStopForm({
                          ...stopForm,
                          travelDuration: e.target.value,
                          travelTime: e.target.value
                        })
                      }
                      className="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                    />
                  </div>
                  <div>
                    <label className="block font-semibold text-slate-700 mb-1">
                      Distance (km)
                    </label>
                    <input
                      type="number"
                      min="0"
                      value={stopForm.distanceKm}
                      onChange={(e) => setStopForm({ ...stopForm, distanceKm: e.target.value })}
                      className="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                    />
                  </div>
                </div>
              </div>

              {/* Halt & Layover Timings */}
              <div className="p-3 rounded-xl bg-violet-50/70 border border-violet-200/80 space-y-3">
                <p className="font-bold text-violet-900 flex items-center gap-1.5">
                  <PauseCircle className="w-3.5 h-3.5 text-violet-600" />
                  <span>Stop Halt & Layover Timings</span>
                </p>
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                  <div>
                    <label className="block font-semibold text-slate-700 mb-1">Arrival Time</label>
                    <input
                      type="text"
                      placeholder="Day 1 • 10:30 AM"
                      value={stopForm.arrivalTime}
                      onChange={(e) => setStopForm({ ...stopForm, arrivalTime: e.target.value })}
                      className="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                    />
                  </div>
                  <div>
                    <label className="block font-semibold text-slate-700 mb-1">Halt Duration</label>
                    <input
                      type="text"
                      placeholder="48h 00m or 4h 30m"
                      value={stopForm.haltDuration}
                      onChange={(e) => setStopForm({ ...stopForm, haltDuration: e.target.value })}
                      className="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                    />
                  </div>
                  <div>
                    <label className="block font-semibold text-slate-700 mb-1">Departure Time</label>
                    <input
                      type="text"
                      placeholder="Day 3 • 10:30 AM"
                      value={stopForm.departureTime}
                      onChange={(e) =>
                        setStopForm({ ...stopForm, departureTime: e.target.value })
                      }
                      className="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                    />
                  </div>
                </div>
              </div>

              <div className="grid grid-cols-1 sm:grid-cols-3 gap-3">
                <div>
                  <label className="block font-semibold text-slate-700 mb-1">Nights</label>
                  <input
                    type="number"
                    min="0"
                    value={stopForm.nights}
                    onChange={(e) => setStopForm({ ...stopForm, nights: e.target.value })}
                    className="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                  />
                </div>
                <div>
                  <label className="block font-semibold text-slate-700 mb-1">
                    Est. Cost ({currencyInfo.symbol})
                  </label>
                  <input
                    type="number"
                    min="0"
                    value={stopForm.estimatedCost}
                    onChange={(e) => setStopForm({ ...stopForm, estimatedCost: e.target.value })}
                    className="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                  />
                </div>
                <div>
                  <label className="block font-semibold text-slate-700 mb-1">
                    Hotel / Stay
                  </label>
                  <input
                    type="text"
                    placeholder="Hotel name..."
                    value={stopForm.accommodation}
                    onChange={(e) => setStopForm({ ...stopForm, accommodation: e.target.value })}
                    className="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                  />
                </div>
              </div>

              <div>
                <label className="block font-semibold text-slate-700 mb-1">Logistics Notes</label>
                <textarea
                  rows="2"
                  placeholder="Luggage forwarding, station transfers, check-in notes..."
                  value={stopForm.notes}
                  onChange={(e) => setStopForm({ ...stopForm, notes: e.target.value })}
                  className="w-full px-3 py-2 border border-slate-300 rounded-xl focus:outline-none focus:border-indigo-500"
                />
              </div>

              <div className="flex items-center justify-end gap-2 pt-2">
                <button
                  type="button"
                  onClick={() => setShowStopModal(false)}
                  className="px-4 py-2 font-semibold text-slate-600 hover:bg-slate-100 rounded-xl"
                >
                  Cancel
                </button>
                <button
                  type="submit"
                  className="px-5 py-2 bg-indigo-600 text-white font-semibold rounded-xl hover:bg-indigo-700"
                >
                  {editingStop ? 'Save Changes' : 'Add Stop to Route'}
                </button>
              </div>
            </form>
          </div>
        </div>
      )}
// ... existing code ...
