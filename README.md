enhanced_flavour_fusion_luxury_restaurant_website-1.jsx
JAVASCRIPT
export default function FlavourFusionWebsite() {
  const menuItems = [
    {
      category: 'Chef Special',
      name: 'Thalassery Dum Biriyani',
      price: '₹299',
      image:
        'https://images.unsplash.com/photo-1701579231349-d7459c40919d?q=80&w=1200&auto=format&fit=crop',
      desc: 'Authentic Malabar-style dum biriyani with jeerakasala rice and rich spices.',
      badge: 'Most Ordered',
    },
    {
      category: 'Indian',
      name: 'Butter Chicken',
      price: '₹260',
      image:
        'https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?q=80&w=1200&auto=format&fit=crop',
      desc: 'Creamy tomato-based curry served with naan or rice.',
      badge: 'Popular',
    },
    {
      category: 'Chinese',
      name: 'Dragon Chicken',
      price: '₹240',
      image:
        'https://images.unsplash.com/photo-1525755662778-989d0524087e?q=80&w=1200&auto=format&fit=crop',
      desc: 'Crispy spicy chicken tossed in Indo-Chinese sauces.',
      badge: 'Spicy',
    },
    {
      category: 'Desserts',
      name: 'Elaneer Pudding',
      price: '₹140',
      image:
        'https://images.unsplash.com/photo-1551024601-bec78aea704b?q=80&w=1200&auto=format&fit=crop',
      desc: 'Refreshing tender coconut pudding with Malabari touch.',
      badge: 'Sweet Favorite',
    },
  ];

  const testimonials = [
    {
      name: 'Ameen Rahman',
      review: 'The best Thalassery Dum Biriyani I have tasted in Kannur. Absolutely authentic!',
    },
    {
      name: 'Nikhila S',
      review: 'Amazing ambience with premium Malabari vibes and delicious food.',
    },
    {
      name: 'Arjun Menon',
      review: 'Loved the Kerala dishes and hospitality. Highly recommended!',
    },
  ];

  return (
    <div className="bg-[#fff8ef] text-gray-900 font-sans overflow-x-hidden">
      {/* Floating Buttons */}
      <div className="fixed bottom-6 right-6 z-50 flex flex-col gap-4">
        <a
          href="https://wa.me/919995797395"
          className="bg-green-500 text-white p-4 rounded-full shadow-2xl hover:scale-110 transition"
        >
          💬
        </a>
        <a
          href="tel:+919995797395"
          className="bg-orange-700 text-white p-4 rounded-full shadow-2xl hover:scale-110 transition"
        >
          📞
        </a>
      </div>

      {/* Hero Section */}
      <section
        className="relative min-h-screen bg-cover bg-center flex items-center justify-center"
        style={{
          backgroundImage:
            "url('https://images.unsplash.com/photo-1552566626-52f8b828add9?q=80&w=1600&auto=format&fit=crop')",
        }}
      >
        <div className="absolute inset-0 bg-black/70"></div>

        <div className="relative z-10 text-center px-6 max-w-5xl animate-pulse">
          <p className="text-yellow-300 tracking-[8px] uppercase mb-4 font-semibold">
            Luxury Malabari Dining Experience
          </p>

          <h1 className="text-6xl md:text-8xl font-extrabold text-white leading-tight drop-shadow-2xl">
            Flavour Fusion
          </h1>

          <p className="mt-6 text-2xl md:text-3xl italic text-yellow-200">
            The Authentic Taste Edition
          </p>

          <p className="mt-8 text-lg text-gray-200 max-w-3xl mx-auto leading-8">
            Bringing together Kerala, Indian, Chinese, and Japanese cuisines with a
            luxurious Malabari touch in the heart of Kannur.
          </p>

          <div className="mt-10 flex flex-wrap justify-center gap-5">
            <a
              href="#menu"
              className="bg-yellow-400 text-black px-8 py-4 rounded-full font-bold hover:scale-105 transition shadow-2xl"
            >
              Explore Menu
            </a>

            <a
              href="#booking"
              className="border-2 border-white text-white px-8 py-4 rounded-full font-bold hover:bg-white hover:text-black transition"
            >
              Reserve Table
            </a>
          </div>

          <div className="mt-10 flex justify-center gap-8 text-yellow-300 text-xl font-semibold">
            <span>⭐ 4.9 Rating</span>
            <span>🍽 5000+ Happy Customers</span>
          </div>
        </div>
      </section>

      {/* Signature Biriyani Section */}
      <section className="py-24 px-6 md:px-20 bg-gradient-to-r from-[#2d1606] to-[#5a2c0d] text-white">
        <div className="grid md:grid-cols-2 gap-16 items-center">
          <div className="relative">
            <img
              src="https://images.unsplash.com/photo-1701579231349-d7459c40919d?q=80&w=1400&auto=format&fit=crop"
              alt="Thalassery Dum Biriyani"
              className="rounded-[40px] shadow-2xl border-4 border-yellow-400 hover:scale-105 transition duration-500"
            />

            <div className="absolute top-5 left-5 bg-yellow-400 text-black px-5 py-2 rounded-full font-bold shadow-lg">
              👑 Chef's Special
            </div>
          </div>

          <div>
            <p className="uppercase tracking-[6px] text-yellow-300 font-semibold mb-3">
              Crown Jewel of Malabar Cuisine
            </p>

            <h2 className="text-5xl font-extrabold leading-tight mb-8">
              Thalassery Dum Biriyani
            </h2>

            <p className="text-lg leading-9 text-gray-200">
              Prepared using fragrant jeerakasala rice, caramelized onions, handpicked
              Malabar spices, and perfectly marinated chicken cooked in authentic dum
              style.
            </p>

            <div className="grid grid-cols-2 gap-4 mt-10">
              {[
                'Jeerakasala Rice',
                'Authentic Malabar Spices',
                'Slow Dum Cooking',
                'Traditional Kerala Recipe',
              ].map((item, i) => (
                <div
                  key={i}
                  className="bg-white/10 border border-yellow-400/30 rounded-2xl p-4 backdrop-blur-sm"
                >
                  ✨ {item}
                </div>
              ))}
            </div>

            <div className="mt-10 flex gap-4 flex-wrap">
              <button className="bg-yellow-400 text-black px-8 py-4 rounded-full font-bold hover:scale-105 transition">
                Order Now
              </button>

              <button className="border border-yellow-300 px-8 py-4 rounded-full font-bold hover:bg-yellow-300 hover:text-black transition">
                Watch Preparation 🎥
              </button>
            </div>
          </div>
        </div>
      </section>

      {/* Cuisine Cards */}
      <section className="py-24 px-6 md:px-20 bg-[#fff3e5] text-center">
        <h2 className="text-5xl font-extrabold text-orange-800 mb-16">
          Explore Our Special Cuisines
        </h2>

        <div className="grid md:grid-cols-4 gap-8">
          {[
            {
              title: 'Kerala Cuisine',
              icon: '🥘',
            },
            {
              title: 'Indian Cuisine',
              icon: '🍛',
            },
            {
              title: 'Chinese Cuisine',
              icon: '🥡',
            },
            {
              title: 'Japanese Cuisine',
              icon: '🍣',
            },
          ].map((item, index) => (
            <div
              key={index}
              className="bg-white rounded-[30px] p-10 shadow-xl hover:-translate-y-3 hover:shadow-2xl transition duration-300"
            >
              <div className="text-6xl mb-6">{item.icon}</div>
              <h3 className="text-2xl font-bold text-orange-700">{item.title}</h3>
            </div>
          ))}
        </div>
      </section>

      {/* Menu Section */}
      <section id="menu" className="py-24 px-6 md:px-20 bg-white">
        <div className="text-center mb-16">
          <p className="uppercase tracking-[6px] text-orange-600 font-semibold">
            Signature Menu
          </p>
          <h2 className="text-5xl font-extrabold text-orange-900 mt-4">
            Our Best Selling Dishes
          </h2>
        </div>

        <div className="grid md:grid-cols-2 gap-10">
          {menuItems.map((item, index) => (
            <div
              key={index}
              className="bg-[#fff8ef] rounded-[30px] overflow-hidden shadow-xl hover:shadow-2xl hover:scale-[1.02] transition duration-300"
            >
              <img
                src={item.image}
                alt={item.name}
                className="h-72 w-full object-cover"
              />

              <div className="p-8">
                <div className="flex justify-between items-start gap-4">
                  <div>
                    <span className="bg-orange-100 text-orange-700 px-4 py-1 rounded-full text-sm font-semibold">
                      {item.badge}
                    </span>

                    <h3 className="text-3xl font-bold mt-4">{item.name}</h3>
                    <p className="mt-4 text-gray-600 leading-7">{item.desc}</p>
                  </div>

                  <span className="text-3xl font-extrabold text-orange-700">
                    {item.price}
                  </span>
                </div>
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* Testimonials */}
      <section className="py-24 px-6 md:px-20 bg-gradient-to-r from-orange-100 to-yellow-100">
        <div className="text-center mb-16">
          <h2 className="text-5xl font-extrabold text-orange-900">
            What Our Customers Say
          </h2>
        </div>

        <div className="grid md:grid-cols-3 gap-8">
          {testimonials.map((item, index) => (
            <div
              key={index}
              className="bg-white rounded-[30px] p-8 shadow-xl hover:shadow-2xl transition"
            >
              <div className="text-yellow-500 text-2xl mb-4">⭐⭐⭐⭐⭐</div>
              <p className="text-gray-700 leading-8 italic">“{item.review}”</p>
              <h4 className="mt-6 font-bold text-orange-700">{item.name}</h4>
            </div>
          ))}
        </div>
      </section>

      {/* Booking Section */}
      <section id="booking" className="py-24 px-6 md:px-20 bg-[#2d1606] text-white">
        <div className="max-w-5xl mx-auto bg-white text-black rounded-[40px] p-10 shadow-2xl">
          <div className="text-center mb-12">
            <h2 className="text-5xl font-extrabold text-orange-800">
              Reserve Your Table
            </h2>
            <p className="mt-4 text-gray-600 text-lg">
              Book your dining experience at Flavour Fusion.
            </p>
          </div>

          <form className="grid md:grid-cols-2 gap-6">
            <input
              type="text"
              placeholder="Your Name"
              className="p-4 rounded-2xl border border-orange-300 focus:outline-none"
            />

            <input
              type="tel"
              placeholder="Phone Number"
              className="p-4 rounded-2xl border border-orange-300 focus:outline-none"
            />

            <input
              type="date"
              className="p-4 rounded-2xl border border-orange-300 focus:outline-none"
            />

            <select className="p-4 rounded-2xl border border-orange-300 focus:outline-none">
              <option>Select Time Slot</option>
              <option>12:00 PM</option>
              <option>1:00 PM</option>
              <option>2:00 PM</option>
              <option>7:00 PM</option>
              <option>8:00 PM</option>
              <option>9:00 PM</option>
            </select>

            <textarea
              rows="4"
              placeholder="Special Requests"
              className="md:col-span-2 p-4 rounded-2xl border border-orange-300 focus:outline-none"
            ></textarea>

            <button
              type="submit"
              className="md:col-span-2 bg-orange-700 hover:bg-orange-800 text-white py-5 rounded-2xl text-xl font-bold transition"
            >
              Confirm Booking ✨
            </button>
          </form>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-black text-white py-16 px-6 md:px-20">
        <div className="grid md:grid-cols-3 gap-10">
          <div>
            <h3 className="text-4xl font-bold text-yellow-400 mb-5">
              Flavour Fusion
            </h3>
            <p className="leading-8 text-gray-300">
              Experience authentic Kerala, Indian, Chinese, and Japanese flavors with
              premium hospitality in Kannur.
            </p>
          </div>

          <div>
            <h4 className="text-2xl font-semibold text-yellow-300 mb-4">
              Location
            </h4>
            <p className="text-gray-300 leading-8">
              Flavour Fusion Restaurant
              <br />
              Kannur, Kerala, India
            </p>
          </div>

          <div>
            <h4 className="text-2xl font-semibold text-yellow-300 mb-4">
              Contact
            </h4>
            <p className="text-gray-300">📧 flavourfusionkannur@gmail.com</p>
            <p className="text-gray-300 mt-3">📞 +91 99957 97395</p>
            <p className="text-gray-300 mt-3">🕒 Open Daily: 11 AM – 11 PM</p>
          </div>
        </div>

        <div className="border-t border-gray-700 mt-12 pt-6 text-center text-gray-400">
          © 2026 Flavour Fusion — Crafted with a Luxury Malabari Touch ✨
        </div>
      </footer>
    </div>
  );
}
