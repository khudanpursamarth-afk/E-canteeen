# E-canteeenexport default function Prul BiteHomePage() {
  const foods = [
    {
      name: 'Masala Dosa',
      price: 60,
      time: '10 mins',
      image:
        'https://images.unsplash.com/photo-1668236543090-82eba5ee5976?q=80&w=800&auto=format&fit=crop'
    },
    {
      name: 'Paneer Butter Masala',
      price: 70,
      time: '15 mins',
      image:
        'https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?q=80&w=800&auto=format&fit=crop'
    },
    {
      name: 'Veg Fried Rice',
      price: 60,
      time: '12 mins',
      image:
        'https://images.unsplash.com/photo-1512058564366-18510be2db19?q=80&w=800&auto=format&fit=crop'
    },
    {
      name: 'Veg Sandwich',
      price: 50,
      time: '8 mins',
      image:
        'https://images.unsplash.com/photo-1528735602780-2552fd46c7af?q=80&w=800&auto=format&fit=crop'
    },
    {
      name: 'Cold Coffee',
      price: 60,
      time: '5 mins',
      image:
        'https://images.unsplash.com/photo-1461023058943-07fcbe16d735?q=80&w=800&auto=format&fit=crop'
    }
  ];

  const reminderFoods = [
    {
      name: 'Paneer Fried Rice',
      oldPrice: 80,
      newPrice: 64,
      timeLeft: '08 mins'
    },
    {
      name: 'Veg Noodles',
      oldPrice: 60,
      newPrice: 48,
      timeLeft: '06 mins'
    },
    {
      name: 'Samosa (2pcs)',
      oldPrice: 30,
      newPrice: 24,
      timeLeft: '05 mins'
    }
  ];

  return (
    <div className="min-h-screen bg-[#f7f8f4] p-4 md:p-8 text-gray-800">
      {/* Header */}
      <div className="bg-white rounded-3xl shadow-sm p-4 flex items-center justify-between mb-6">
        <div>
          <h1 className="text-3xl font-bold text-green-700">CampusBite</h1>
          <p className="text-gray-500">E-Canteen</p>
        </div>

        <div className="flex items-center gap-4">
          <div className="hidden md:block text-right">
            <p className="font-semibold">Hi, Ananya 👋</p>
            <p className="text-sm text-gray-500">B.Tech - 3rd Year</p>
          </div>

          <img
            src="https://i.pravatar.cc/100"
            className="w-14 h-14 rounded-full"
          />
        </div>
      </div>

      {/* Hero Section */}
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-6">
        <div className="lg:col-span-2 bg-white rounded-3xl p-6 shadow-sm flex flex-col md:flex-row items-center justify-between">
          <div>
            <h2 className="text-4xl font-bold mb-3">
              Good Afternoon,
              <br />
              Ananya!
            </h2>

            <p className="text-gray-500 mb-6">
              Healthy food, happy life.
              <br />
              Let’s make your day better with good meals.
            </p>

            <button className="bg-green-600 text-white px-6 py-3 rounded-2xl font-semibold hover:bg-green-700 transition">
              View Menu
            </button>
          </div>

          <img
            src="https://images.unsplash.com/photo-1552566626-52f8b828add9?q=80&w=1200&auto=format&fit=crop"
            className="w-full md:w-80 rounded-2xl mt-6 md:mt-0"
          />
        </div>

        <div className="space-y-6">
          <div className="bg-[#edf7e9] rounded-3xl p-6 shadow-sm">
            <div className="flex justify-between items-center mb-4">
              <h3 className="font-semibold text-xl">My Wallet</h3>
              <span className="text-3xl">💳</span>
            </div>

            <h1 className="text-4xl font-bold mb-2">₹1,250</h1>
            <p className="text-gray-500 mb-4">Out of ₹2,000</p>

            <button className="w-full bg-green-600 text-white py-3 rounded-2xl font-semibold">
              Add Money
            </button>
          </div>

          <div className="bg-white rounded-3xl p-5 shadow-sm flex items-center justify-between">
            <div>
              <h3 className="font-bold text-lg">Canteen Buddy</h3>
              <p className="text-gray-500 text-sm mb-2">
                Here to help you!
              </p>

              <button className="text-green-700 font-semibold">
                How it works?
              </button>
            </div>

            <img
              src="https://cdn-icons-png.flaticon.com/512/4140/4140048.png"
              className="w-24"
            />
          </div>
        </div>
      </div>

      {/* Status Cards */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-6">
        <div className="bg-white rounded-3xl p-6 shadow-sm">
          <h3 className="text-lg font-semibold mb-3">Current Lunch Slot</h3>
          <h1 className="text-3xl font-bold">12:00 PM - 1:00 PM</h1>
          <p className="text-gray-500 mt-2">For: B.Tech + BCA</p>

          <div className="mt-4">
            <div className="w-full bg-gray-200 h-3 rounded-full overflow-hidden">
              <div className="bg-green-500 w-2/3 h-full"></div>
            </div>
            <p className="text-sm text-green-700 mt-2">32 mins left</p>
          </div>
        </div>

        <div className="bg-white rounded-3xl p-6 shadow-sm">
          <h3 className="text-lg font-semibold mb-3">Seat Availability</h3>
          <h1 className="text-5xl font-bold text-green-600">24</h1>
          <p className="text-gray-500 mt-2">Seats Available</p>
        </div>

        <div className="bg-white rounded-3xl p-6 shadow-sm">
          <h3 className="text-lg font-semibold mb-3">Queue Status</h3>
          <h1 className="text-4xl font-bold text-purple-600">Low</h1>
          <p className="text-gray-500 mt-2">5 Orders Ahead</p>
        </div>
      </div>

      {/* Categories */}
      <div className="bg-white rounded-3xl shadow-sm p-5 mb-6 overflow-x-auto">
        <div className="flex gap-6 min-w-max">
          {[
            'Breakfast',
            'Lunch',
            'Snacks',
            'Beverages',
            'Juices',
            'South Indian',
            'Chinese',
            'Meals'
          ].map((item) => (
            <button
              key={item}
              className="bg-[#f5f7f2] hover:bg-green-100 px-5 py-3 rounded-2xl font-medium"
            >
              {item}
            </button>
          ))}
        </div>
      </div>

      {/* Food Cards */}
      <div className="mb-6">
        <div className="flex justify-between items-center mb-4">
          <h2 className="text-2xl font-bold">Popular Items</h2>
          <button className="text-green-700 font-semibold">View All</button>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-5">
          {foods.map((food) => (
            <div
              key={food.name}
              className="bg-white rounded-3xl overflow-hidden shadow-sm hover:shadow-md transition"
            >
              <img
                src={food.image}
                className="h-48 w-full object-cover"
              />

              <div className="p-4">
                <h3 className="font-bold text-lg mb-2">{food.name}</h3>

                <div className="flex justify-between items-center mb-3">
                  <p className="text-xl font-bold text-green-700">
                    ₹{food.price}
                  </p>
                  <p className="text-sm text-gray-500">{food.time}</p>
                </div>

                <button className="w-full bg-green-600 hover:bg-green-700 text-white py-2 rounded-2xl font-semibold">
                  Add
                </button>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* Reminder Section */}
      <div className="bg-[#fff6e8] rounded-3xl p-6 shadow-sm mb-6">
        <div className="flex justify-between items-center mb-5">
          <div>
            <h2 className="text-2xl font-bold">Food Reminder 🍽️</h2>
            <p className="text-gray-600">
              These items were not collected. Help reduce food wastage.
            </p>
          </div>

          <button className="text-orange-600 font-semibold">
            View All
          </button>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-5">
          {reminderFoods.map((item) => (
            <div
              key={item.name}
              className="bg-white rounded-2xl p-5 border border-orange-100"
            >
              <h3 className="font-bold text-lg mb-3">{item.name}</h3>

              <div className="flex gap-3 items-center mb-3">
                <span className="line-through text-gray-400">
                  ₹{item.oldPrice}
                </span>
                <span className="text-2xl font-bold text-orange-600">
                  ₹{item.newPrice}
                </span>
              </div>

              <p className="text-sm text-orange-600 mb-4">
                Available for {item.timeLeft}
              </p>

              <button className="w-full border border-orange-400 text-orange-600 py-2 rounded-2xl font-semibold hover:bg-orange-50">
                Pick Now
              </button>
            </div>
          ))}
        </div>
      </div>

      {/* Bottom Navigation */}
      <div className="bg-white rounded-3xl shadow-sm p-5 grid grid-cols-2 md:grid-cols-5 gap-4 text-center">
        {[
          'Home',
          'Menu',
          'Orders',
          'Seat Booking',
          'Profile'
        ].map((item) => (
          <button
            key={item}
            className="bg-[#f7f8f4] hover:bg-green-100 py-4 rounded-2xl font-medium"
          >
            {item}
          </button>
        ))}
      </div>
    </div>
  );
}
