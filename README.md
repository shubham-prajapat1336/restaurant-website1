//Now I'll create the complete restaurant website with a stunning red and white theme:
//Action: file_editor create /app/frontend/src/mockData.js --file-text "// Mock data for The Caveland Restaurant

export const restaurantInfo = {
  name: \"The Caveland Restaurant\",
  tagline: \"Experience Culinary Excellence\",
  address: \"Hotel Gitanjali, Tonk Rd, near Epip (India Gate), Sitapura Industrial Area, Sitapura, Jaipur, Rajasthan 302033\",
  phone: \"+91 6367526628,
  email: \"shubhamprajapat094@gmail.com\",
  hours: {
    weekdays: \"11:00 AM - 11:30 PM\",
    weekends: \"11:00 AM - 11:30 PM\"
  },
  socialMedia: {
    facebook: \"#\",
    instagram: \"shubhamprajapat094\",
    twitter: \"#\"
  }
};

export const menuCategories = [
  {
    id: 1,
    name: \"Starters\",
    items: [
      { id: 1, name: \"Paneer Tikka\", description: \"Grilled cottage cheese with aromatic spices\", price: \"₹280\", image: \"https://images.unsplash.com/photo-1625398407796-82650a8c135f?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwzfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\", veg: true, popular: true },
      { id: 2, name: \"Chicken Malai Tikka\", description: \"Creamy chicken tikka marinated in rich spices\", price: \"₹320\", image: \"https://images.unsplash.com/photo-1585937421612-70a008356fbe?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwxfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\", veg: false },
      { id: 3, name: \"Stuffed Mushroom\", description: \"Button mushrooms stuffed with cheese and herbs\", price: \"₹260\", veg: true },
      { id: 4, name: \"Tandoori Wings\", description: \"Spicy chicken wings grilled to perfection\", price: \"₹340\", veg: false, popular: true }
    ]
  },
  {
    id: 2,
    name: \"Main Course\",
    items: [
      { id: 5, name: \"Butter Chicken\", description: \"Tender chicken in rich tomato gravy\", price: \"₹420\", image: \"https://images.unsplash.com/photo-1589302168068-964664d93dc0?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwyfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\", veg: false, popular: true },
      { id: 6, name: \"Dal Makhani\", description: \"Slow-cooked black lentils with butter and cream\", price: \"₹280\", veg: true, popular: true },
      { id: 7, name: \"Paneer Lababdar\", description: \"Cottage cheese in creamy tomato gravy\", price: \"₹360\", image: \"https://images.pexels.com/photos/6297198/pexels-photo-6297198.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940\", veg: true },
      { id: 8, name: \"Mutton Rogan Josh\", description: \"Aromatic lamb curry with Kashmiri spices\", price: \"₹520\", veg: false },
      { id: 9, name: \"Biryani Special\", description: \"Fragrant basmati rice with choice of protein\", price: \"₹380\", image: \"https://images.pexels.com/photos/17223835/pexels-photo-17223835.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940\", veg: false, popular: true }
    ]
  },
  {
    id: 3,
    name: \"Breads & Rice\",
    items: [
      { id: 10, name: \"Butter Naan\", description: \"Soft leavened bread brushed with butter\", price: \"₹60\", veg: true },
      { id: 11, name: \"Garlic Naan\", description: \"Naan topped with garlic and coriander\", price: \"₹80\", veg: true },
      { id: 12, name: \"Stuffed Kulcha\", description: \"Bread stuffed with spiced potatoes\", price: \"₹100\", veg: true },
      { id: 13, name: \"Jeera Rice\", description: \"Basmati rice tempered with cumin\", price: \"₹180\", veg: true }
    ]
  },
  {
    id: 4,
    name: \"Desserts\",
    items: [
      { id: 14, name: \"Gulab Jamun\", description: \"Deep-fried dumplings soaked in sugar syrup\", price: \"₹120\", veg: true },
      { id: 15, name: \"Rasmalai\", description: \"Soft cheese patties in sweet milk\", price: \"₹140\", veg: true },
      { id: 16, name: \"Kulfi\", description: \"Traditional Indian ice cream\", price: \"₹100\", veg: true }
    ]
  }
];

export const specialOffers = [
  {
    id: 1,
    title: \"Happy Hours\",
    description: \"Get 20% off on all beverages and starters\",
    time: \"4:00 PM - 7:00 PM\",
    days: \"Monday to Friday\",
    discount: \"20% OFF\"
  },
  {
    id: 2,
    title: \"Weekend Buffet\",
    description: \"All you can eat buffet with unlimited options\",
    time: \"12:00 PM - 4:00 PM\",
    days: \"Saturday & Sunday\",
    price: \"₹899 per person\"
  },
  {
    id: 3,
    title: \"Family Pack\",
    description: \"Complete meal for 4 people with dessert\",
    price: \"₹1999\",
    days: \"All Days\"
  }
];

export const galleryImages = [
  { id: 1, url: \"https://images.unsplash.com/photo-1585937421612-70a008356fbe?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwxfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\", alt: \"Traditional Indian Curry\" },
  { id: 2, url: \"https://images.unsplash.com/photo-1625398407796-82650a8c135f?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwzfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\", alt: \"South Indian Thali\" },
  { id: 3, url: \"https://images.unsplash.com/photo-1589302168068-964664d93dc0?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwyfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\", alt: \"Misal Pav\" },
  { id: 4, url: \"https://images.pexels.com/photos/17223835/pexels-photo-17223835.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940\", alt: \"Biryani Special\" },
  { id: 5, url: \"https://images.pexels.com/photos/6297198/pexels-photo-6297198.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940\", alt: \"Gourmet Plating\" },
  { id: 6, url: \"https://images.pexels.com/photos/32525175/pexels-photo-32525175.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940\", alt: \"Elegant Dishes\" }
];

export const testimonials = [
  {
    id: 1,
    name: \"Rajesh Kumar\",
    rating: 5,
    comment: \"Amazing food and excellent service! The butter chicken is to die for.\",
    date: \"2 weeks ago\"
  },
  {
    id: 2,
    name: \"Priya Sharma\",
    rating: 5,
    comment: \"Perfect ambiance for family dinners. The buffet is worth every penny!\",
    date: \"1 month ago\"
  },
  {
    id: 3,
    name: \"Amit Patel\",
    rating: 4,
    comment: \"Great place for celebrations. Staff is very courteous and helpful.\",
    date: \"3 weeks ago\"
  }
];
"


//index.js

Action: file_editor str_replace /app/frontend/src/index.css --old-str "@layer base {
  :root {
        --background: 0 0% 100%;
        --foreground: 0 0% 3.9%;
        --card: 0 0% 100%;
        --card-foreground: 0 0% 3.9%;
        --popover: 0 0% 100%;
        --popover-foreground: 0 0% 3.9%;
        --primary: 0 0% 9%;
        --primary-foreground: 0 0% 98%;
        --secondary: 0 0% 96.1%;
        --secondary-foreground: 0 0% 9%;
        --muted: 0 0% 96.1%;
        --muted-foreground: 0 0% 45.1%;
        --accent: 0 0% 96.1%;
        --accent-foreground: 0 0% 9%;
        --destructive: 0 84.2% 60.2%;
        --destructive-foreground: 0 0% 98%;
        --border: 0 0% 89.8%;
        --input: 0 0% 89.8%;
        --ring: 0 0% 3.9%;
        --chart-1: 12 76% 61%;
        --chart-2: 173 58% 39%;
        --chart-3: 197 37% 24%;
        --chart-4: 43 74% 66%;
        --chart-5: 27 87% 67%;
        --radius: 0.5rem;
    }
  .dark {
        --background: 0 0% 3.9%;
        --foreground: 0 0% 98%;
        --card: 0 0% 3.9%;
        --card-foreground: 0 0% 98%;
        --popover: 0 0% 3.9%;
        --popover-foreground: 0 0% 98%;
        --primary: 0 0% 98%;
        --primary-foreground: 0 0% 9%;
        --secondary: 0 0% 14.9%;
        --secondary-foreground: 0 0% 98%;
        --muted: 0 0% 14.9%;
        --muted-foreground: 0 0% 63.9%;
        --accent: 0 0% 14.9%;
        --accent-foreground: 0 0% 98%;
        --destructive: 0 62.8% 30.6%;
        --destructive-foreground: 0 0% 98%;
        --border: 0 0% 14.9%;
        --input: 0 0% 14.9%;
        --ring: 0 0% 83.1%;
        --chart-1: 220 70% 50%;
        --chart-2: 160 60% 45%;
        --chart-3: 30 80% 55%;
        --chart-4: 280 65% 60%;
        --chart-5: 340 75% 55%;
    }
}" --new-str "@layer base {
  :root {
        --background: 0 0% 100%;
        --foreground: 0 0% 10%;
        --card: 0 0% 100%;
        --card-foreground: 0 0% 10%;
        --popover: 0 0% 100%;
        --popover-foreground: 0 0% 10%;
        --primary: 0 72% 51%;
        --primary-foreground: 0 0% 100%;
        --secondary: 0 0% 96%;
        --secondary-foreground: 0 0% 10%;
        --muted: 0 0% 96%;
        --muted-foreground: 0 0% 45%;
        --accent: 0 72% 51%;
        --accent-foreground: 0 0% 100%;
        --destructive: 0 84.2% 60.2%;
        --destructive-foreground: 0 0% 98%;
        --border: 0 0% 90%;
        --input: 0 0% 90%;
        --ring: 0 72% 51%;
        --chart-1: 0 72% 51%;
        --chart-2: 0 60% 40%;
        --chart-3: 0 50% 30%;
        --chart-4: 0 0% 20%;
        --chart-5: 0 0% 40%;
        --radius: 0.5rem;
    }
  .dark {
        --background: 0 0% 7%;
        --foreground: 0 0% 98%;
        --card: 0 0% 10%;
        --card-foreground: 0 0% 98%;
        --popover: 0 0% 10%;
        --popover-foreground: 0 0% 98%;
        --primary: 0 72% 51%;
        --primary-foreground: 0 0% 100%;
        --secondary: 0 0% 15%;
        --secondary-foreground: 0 0% 98%;
        --muted: 0 0% 15%;
        --muted-foreground: 0 0% 64%;
        --accent: 0 72% 51%;
        --accent-foreground: 0 0% 100%;
        --destructive: 0 62.8% 30.6%;
        --destructive-foreground: 0 0% 98%;
        --border: 0 0% 20%;
        --input: 0 0% 20%;
        --ring: 0 72% 51%;
        --chart-1: 0 72% 51%;
        --chart-2: 0 60% 40%;
        --chart-3: 0 50% 30%;
        --chart-4: 0 0% 60%;
        --chart-5: 0 0% 80%;
    }
}"
//Observation: String replacement failed: No replacement was performed, `old_str` did not appear verbatim in /app/frontend/src/index.css.

//Action: file_editor view /app/frontend/src/index.css
Observation: [Showing lines 1-116 of 116 total] /app/frontend/src/index.css:
1|@tailwind base;
2|@tailwind components;
3|@tailwind utilities;
4|
5|body {
6|    margin: 0;
7|    font-family:
8|        -apple-system, BlinkMacSystemFont, "Segoe UI", "Roboto", "Oxygen",
9|        "Ubuntu", "Cantarell", "Fira Sans", "Droid Sans", "Helvetica Neue",
10|        sans-serif;
11|    -webkit-font-smoothing: antialiased;
12|    -moz-osx-font-smoothing: grayscale;
13|}
14|
15|code {
16|    font-family:
17|        source-code-pro, Menlo, Monaco, Consolas, "Courier New", monospace;
18|}
19|
20|@layer base {
21|    :root {
22|        --background: 0 0% 100%;
23|        --foreground: 0 0% 3.9%;
24|        --card: 0 0% 100%;
25|        --card-foreground: 0 0% 3.9%;
26|        --popover: 0 0% 100%;
27|        --popover-foreground: 0 0% 3.9%;
28|        --primary: 0 0% 9%;
29|        --primary-foreground: 0 0% 98%;
30|        --secondary: 0 0% 96.1%;
31|        --secondary-foreground: 0 0% 9%;
32|        --muted: 0 0% 96.1%;
33|        --muted-foreground: 0 0% 45.1%;
34|        --accent: 0 0% 96.1%;
35|        --accent-foreground: 0 0% 9%;
36|        --destructive: 0 84.2% 60.2%;
37|        --destructive-foreground: 0 0% 98%;
38|        --border: 0 0% 89.8%;
39|        --input: 0 0% 89.8%;
40|        --ring: 0 0% 3.9%;
41|        --chart-1: 12 76% 61%;
42|        --chart-2: 173 58% 39%;
43|        --chart-3: 197 37% 24%;
44|        --chart-4: 43 74% 66%;
45|        --chart-5: 27 87% 67%;
46|        --radius: 0.5rem;
47|    }
48|    .dark {
49|        --background: 0 0% 3.9%;
50|        --foreground: 0 0% 98%;
51|        --card: 0 0% 3.9%;
52|        --card-foreground: 0 0% 98%;
53|        --popover: 0 0% 3.9%;
54|        --popover-foreground: 0 0% 98%;
55|        --primary: 0 0% 98%;
56|        --primary-foreground: 0 0% 9%;
57|        --secondary: 0 0% 14.9%;
58|        --secondary-foreground: 0 0% 98%;
59|        --muted: 0 0% 14.9%;
60|        --muted-foreground: 0 0% 63.9%;
61|        --accent: 0 0% 14.9%;
62|        --accent-foreground: 0 0% 98%;
63|        --destructive: 0 62.8% 30.6%;
64|        --destructive-foreground: 0 0% 98%;
65|        --border: 0 0% 14.9%;
66|        --input: 0 0% 14.9%;
67|        --ring: 0 0% 83.1%;
68|        --chart-1: 220 70% 50%;
69|        --chart-2: 160 60% 45%;
70|        --chart-3: 30 80% 55%;
71|        --chart-4: 280 65% 60%;
72|        --chart-5: 340 75% 55%;
73|    }
74|}
75|
76|@layer base {
77|    * {
78|        @apply border-border;
79|    }
80|    body {
81|        @apply bg-background text-foreground;
82|    }
83|}
84|
85|@layer base {
86|    [data-debug-wrapper="true"] {
87|        display: contents !important;
88|    }
89|
90|    [data-debug-wrapper="true"] > * {
91|        margin-left: inherit;
92|        margin-right: inherit;
93|        margin-top: inherit;
94|        margin-bottom: inherit;
95|        padding-left: inherit;
96|        padding-right: inherit;
97|        padding-top: inherit;
98|        padding-bottom: inherit;
99|        column-gap: inherit;
100|        row-gap: inherit;
101|        gap: inherit;
102|        border-left-width: inherit;
103|        border-right-width: inherit;
104|        border-top-width: inherit;
105|        border-bottom-width: inherit;
106|        border-left-style: inherit;
107|        border-right-style: inherit;
108|        border-top-style: inherit;
109|        border-bottom-style: inherit;
110|        border-left-color: inherit;
111|        border-right-color: inherit;
112|        border-top-color: inherit;
113|        border-bottom-color: inherit;
114|    }
115|}
116|
[End of file]

//header.jsx
--file-text "import React, { useState, useEffect } from 'react';
import { Menu, X, Phone, Clock } from 'lucide-react';
import { Button } from './ui/button';

export const Header = () => {
  const [isScrolled, setIsScrolled] = useState(false);
  const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false);

  useEffect(() => {
    const handleScroll = () => {
      setIsScrolled(window.scrollY > 20);
    };
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  const scrollToSection = (id) => {
    const element = document.getElementById(id);
    if (element) {
      element.scrollIntoView({ behavior: 'smooth' });
      setIsMobileMenuOpen(false);
    }
  };

  const navLinks = [
    { id: 'home', label: 'Home' },
    { id: 'about', label: 'About' },
    { id: 'menu', label: 'Menu' },
    { id: 'gallery', label: 'Gallery' },
    { id: 'offers', label: 'Offers' },
    { id: 'contact', label: 'Contact' }
  ];

  return (
    <header
      className={`fixed top-0 left-0 right-0 z-50 transition-all duration-300 ${
        isScrolled
          ? 'bg-white shadow-md'
          : 'bg-white/95 backdrop-blur-sm'
      }`}
    >
      <div className=\"container mx-auto px-4 py-4\">
        <div className=\"flex items-center justify-between\">
          {/* Logo */}
          <div className=\"flex items-center space-x-2\">
            <div className=\"w-10 h-10 bg-gradient-to-br from-red-600 to-red-500 rounded-full flex items-center justify-center\">
              <span className=\"text-white font-bold text-xl\">C</span>
            </div>
            <div>
              <h1 className=\"text-xl font-bold text-gray-900\">The Caveland</h1>
              <p className=\"text-xs text-red-600\">Restaurant</p>
            </div>
          </div>

          {/* Desktop Navigation */}
          <nav className=\"hidden lg:flex items-center space-x-8\">
            {navLinks.map((link) => (
              <button
                key={link.id}
                onClick={() => scrollToSection(link.id)}
                className=\"text-gray-700 hover:text-red-600 font-medium transition-colors duration-200 relative group\"
              >
                {link.label}
                <span className=\"absolute bottom-0 left-0 w-0 h-0.5 bg-red-600 transition-all duration-200 group-hover:w-full\"></span>
              </button>
            ))}
          </nav>

          {/* CTA Button */}
          <div className=\"hidden lg:flex items-center space-x-4\">
            <div className=\"flex items-center space-x-2 text-gray-700\">
              <Clock className=\"w-4 h-4 text-red-600\" />
              <span className=\"text-sm\">11 AM - 11:30 PM</span>
            </div>
            <Button
              onClick={() => scrollToSection('reservation')}
              className=\"bg-red-600 hover:bg-red-700 text-white px-6\"
            >
              <Phone className=\"w-4 h-4 mr-2\" />
              Book Table
            </Button>
          </div>

          {/* Mobile Menu Button */}
          <button
            onClick={() => setIsMobileMenuOpen(!isMobileMenuOpen)}
            className=\"lg:hidden text-gray-700 hover:text-red-600 transition-colors\"
          >
            {isMobileMenuOpen ? (
              <X className=\"w-6 h-6\" />
            ) : (
              <Menu className=\"w-6 h-6\" />
            )}
          </button>
        </div>

        {/* Mobile Menu */}
        {isMobileMenuOpen && (
          <div className=\"lg:hidden mt-4 pb-4 animate-in slide-in-from-top duration-300\">
            <nav className=\"flex flex-col space-y-3\">
              {navLinks.map((link) => (
                <button
                  key={link.id}
                  onClick={() => scrollToSection(link.id)}
                  className=\"text-left text-gray-700 hover:text-red-600 font-medium py-2 border-b border-gray-100 transition-colors\"
                >
                  {link.label}
                </button>
              ))}
              <Button
                onClick={() => scrollToSection('reservation')}
                className=\"bg-red-600 hover:bg-red-700 text-white mt-4\"
              >
                <Phone className=\"w-4 h-4 mr-2\" />
                Book Table
              </Button>
            </nav>
          </div>
        )}
      </div>
    </header>
  );
};
"
Observation: Create successful: /app/frontend/src/components/Header.jsx

footer.jsx

Action: file_editor create /app/frontend/src/components/Footer.jsx --file-text "import React from 'react';
import { MapPin, Phone, Mail, Clock, Facebook, Instagram, Twitter } from 'lucide-react';
import { restaurantInfo } from '../mockData';

export const Footer = () => {
  const currentYear = new Date().getFullYear();

  return (
    <footer className=\"bg-gray-900 text-gray-300\">
      <div className=\"container mx-auto px-4 py-12\">
        <div className=\"grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8\">
          {/* About Section */}
          <div>
            <div className=\"flex items-center space-x-2 mb-4\">
              <div className=\"w-10 h-10 bg-gradient-to-br from-red-600 to-red-500 rounded-full flex items-center justify-center\">
                <span className=\"text-white font-bold text-xl\">C</span>
              </div>
              <div>
                <h3 className=\"text-white font-bold text-lg\">The Caveland</h3>
                <p className=\"text-xs text-red-500\">Restaurant</p>
              </div>
            </div>
            <p className=\"text-sm leading-relaxed\">
              {restaurantInfo.tagline}. Serving delicious Indian cuisine with a perfect blend of tradition and modern elegance.
            </p>
          </div>

          {/* Quick Links */}
          <div>
            <h4 className=\"text-white font-semibold mb-4 text-lg\">Quick Links</h4>
            <ul className=\"space-y-2\">
              {['Home', 'About', 'Menu', 'Gallery', 'Offers', 'Contact'].map((link) => (
                <li key={link}>
                  <a
                    href={`#${link.toLowerCase()}`}
                    className=\"text-sm hover:text-red-500 transition-colors duration-200 inline-block\"
                  >
                    {link}
                  </a>
                </li>
              ))}
            </ul>
          </div>

          {/* Contact Info */}
          <div>
            <h4 className=\"text-white font-semibold mb-4 text-lg\">Contact Us</h4>
            <ul className=\"space-y-3\">
              <li className=\"flex items-start space-x-3\">
                <MapPin className=\"w-5 h-5 text-red-500 mt-1 flex-shrink-0\" />
                <span className=\"text-sm\">{restaurantInfo.address}</span>
              </li>
              <li className=\"flex items-center space-x-3\">
                <Phone className=\"w-5 h-5 text-red-500 flex-shrink-0\" />
                <span className=\"text-sm\">{restaurantInfo.phone}</span>
              </li>
              <li className=\"flex items-center space-x-3\">
                <Mail className=\"w-5 h-5 text-red-500 flex-shrink-0\" />
                <span className=\"text-sm\">{restaurantInfo.email}</span>
              </li>
            </ul>
          </div>

          {/* Opening Hours */}
          <div>
            <h4 className=\"text-white font-semibold mb-4 text-lg\">Opening Hours</h4>
            <div className=\"space-y-3\">
              <div className=\"flex items-start space-x-3\">
                <Clock className=\"w-5 h-5 text-red-500 mt-1 flex-shrink-0\" />
                <div className=\"text-sm\">
                  <p className=\"font-medium text-white\">Everyday</p>
                  <p>{restaurantInfo.hours.weekdays}</p>
                </div>
              </div>
              <div className=\"pt-3 border-t border-gray-800\">
                <p className=\"text-sm font-medium text-white mb-2\">Follow Us</p>
                <div className=\"flex space-x-4\">
                  <a
                    href={restaurantInfo.socialMedia.facebook}
                    className=\"w-8 h-8 bg-gray-800 hover:bg-red-600 rounded-full flex items-center justify-center transition-colors duration-200\"
                    aria-label=\"Facebook\"
                  >
                    <Facebook className=\"w-4 h-4\" />
                  </a>
                  <a
                    href={restaurantInfo.socialMedia.instagram}
                    className=\"w-8 h-8 bg-gray-800 hover:bg-red-600 rounded-full flex items-center justify-center transition-colors duration-200\"
                    aria-label=\"Instagram\"
                  >
                    <Instagram className=\"w-4 h-4\" />
                  </a>
                  <a
                    href={restaurantInfo.socialMedia.twitter}
                    className=\"w-8 h-8 bg-gray-800 hover:bg-red-600 rounded-full flex items-center justify-center transition-colors duration-200\"
                    aria-label=\"Twitter\"
                  >
                    <Twitter className=\"w-4 h-4\" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        {/* Bottom Bar */}
        <div className=\"border-t border-gray-800 mt-10 pt-6\">
          <div className=\"flex flex-col md:flex-row justify-between items-center space-y-4 md:space-y-0\">
            <p className=\"text-sm\">
              © {currentYear} The Caveland Restaurant. All rights reserved.
            </p>
            <div className=\"flex space-x-6 text-sm\">
              <a href=\"#\" className=\"hover:text-red-500 transition-colors\">
                Privacy Policy
              </a>
              <a href=\"#\" className=\"hover:text-red-500 transition-colors\">
                Terms of Service
              </a>
            </div>
          </div>
        </div>
      </div>
    </footer>
  );
};
"
Observation: Create successful: /app/frontend/src/components/Footer.jsx

hero.jsx

Action: file_editor create /app/frontend/src/components/Hero.jsx --file-text "import React from 'react';
import { ArrowRight, Utensils } from 'lucide-react';
import { Button } from './ui/button';

export const Hero = () => {
  const scrollToSection = (id) => {
    const element = document.getElementById(id);
    if (element) {
      element.scrollIntoView({ behavior: 'smooth' });
    }
  };

  return (
    <section id=\"home\" className=\"relative min-h-screen flex items-center pt-20\">
      {/* Background Image with Overlay */}
      <div className=\"absolute inset-0 z-0\">
        <img
          src=\"https://images.pexels.com/photos/32399761/pexels-photo-32399761.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940\"
          alt=\"The Caveland Restaurant Interior\"
          className=\"w-full h-full object-cover\"
        />
        <div className=\"absolute inset-0 bg-gradient-to-r from-black/80 via-black/60 to-black/40\"></div>
      </div>

      {/* Content */}
      <div className=\"container mx-auto px-4 relative z-10\">
        <div className=\"max-w-3xl\">
          {/* Badge */}
          <div className=\"inline-flex items-center space-x-2 bg-red-600/20 backdrop-blur-sm border border-red-500/30 rounded-full px-4 py-2 mb-6 animate-in slide-in-from-left duration-700\">
            <Utensils className=\"w-4 h-4 text-red-500\" />
            <span className=\"text-red-400 text-sm font-medium\">Authentic Indian Cuisine</span>
          </div>

          {/* Main Heading */}
          <h1 className=\"text-5xl md:text-6xl lg:text-7xl font-bold text-white mb-6 leading-tight animate-in slide-in-from-left duration-700 delay-100\">
            Experience
            <span className=\"block text-red-500 mt-2\">Culinary Excellence</span>
          </h1>

          {/* Description */}
          <p className=\"text-lg md:text-xl text-gray-300 mb-8 leading-relaxed max-w-2xl animate-in slide-in-from-left duration-700 delay-200\">
            Indulge in the finest dining experience at The Caveland Restaurant. Where tradition meets modern elegance in every dish we serve.
          </p>

          {/* CTA Buttons */}
          <div className=\"flex flex-col sm:flex-row gap-4 animate-in slide-in-from-left duration-700 delay-300\">
            <Button
              onClick={() => scrollToSection('reservation')}
              className=\"bg-red-600 hover:bg-red-700 text-white px-8 py-6 text-lg group\"
            >
              Reserve Your Table
              <ArrowRight className=\"w-5 h-5 ml-2 group-hover:translate-x-1 transition-transform\" />
            </Button>
            <Button
              onClick={() => scrollToSection('menu')}
              variant=\"outline\"
              className=\"border-2 border-white text-white hover:bg-white hover:text-gray-900 px-8 py-6 text-lg backdrop-blur-sm\"
            >
              Explore Menu
            </Button>
          </div>

          {/* Info Cards */}
          <div className=\"grid grid-cols-1 sm:grid-cols-3 gap-4 mt-12 animate-in slide-in-from-bottom duration-700 delay-500\">
            <div className=\"bg-white/10 backdrop-blur-md border border-white/20 rounded-lg p-4\">
              <p className=\"text-red-400 text-sm font-medium mb-1\">Opening Hours</p>
              <p className=\"text-white font-semibold\">11 AM - 11:30 PM</p>
            </div>
            <div className=\"bg-white/10 backdrop-blur-md border border-white/20 rounded-lg p-4\">
              <p className=\"text-red-400 text-sm font-medium mb-1\">Special Offer</p>
              <p className=\"text-white font-semibold\">Happy Hour 4-7 PM</p>
            </div>
            <div className=\"bg-white/10 backdrop-blur-md border border-white/20 rounded-lg p-4\">
              <p className=\"text-red-400 text-sm font-medium mb-1\">Location</p>
              <p className=\"text-white font-semibold\">Sitapura, Jaipur</p>
            </div>
          </div>
        </div>
      </div>

      {/* Scroll Indicator */}
      <div className=\"absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce\">
        <div className=\"w-6 h-10 border-2 border-white/50 rounded-full flex items-start justify-center p-2\">
          <div className=\"w-1 h-3 bg-white/50 rounded-full\"></div>
        </div>
      </div>
    </section>
  );
};
"
Observation: Create successful: /app/frontend/src/components/Hero.jsx
about.jsx

Action: file_editor create /app/frontend/src/components/About.jsx --file-text "import React from 'react';
import { Check, Award, Users, Heart } from 'lucide-react';

export const About = () => {
  const features = [
    { icon: Award, title: 'Premium Quality', description: 'Finest ingredients sourced fresh daily' },
    { icon: Users, title: 'Expert Chefs', description: 'Experienced culinary masters' },
    { icon: Heart, title: 'Made with Love', description: 'Every dish crafted with passion' }
  ];

  const highlights = [
    'Authentic Indian flavors',
    'Modern dining ambiance',
    'All you can eat buffet',
    'Happy hour specials',
    'Family-friendly atmosphere',
    'Reservations available'
  ];

  return (
    <section id=\"about\" className=\"py-20 bg-gradient-to-b from-white to-gray-50\">
      <div className=\"container mx-auto px-4\">
        <div className=\"grid grid-cols-1 lg:grid-cols-2 gap-12 items-center\">
          {/* Image Grid */}
          <div className=\"relative\">
            <div className=\"grid grid-cols-2 gap-4\">
              <div className=\"space-y-4\">
                <div className=\"relative h-64 rounded-2xl overflow-hidden group\">
                  <img
                    src=\"https://images.unsplash.com/photo-1768051297578-1ea70392c307?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDQ2NDF8MHwxfHNlYXJjaHwzfHxlbGVnYW50JTIwcmVzdGF1cmFudCUyMGludGVyaW9yfGVufDB8fHx8MTc3NDgwNjQzMXww&ixlib=rb-4.1.0&q=85\"
                    alt=\"Restaurant Interior\"
                    className=\"w-full h-full object-cover group-hover:scale-110 transition-transform duration-500\"
                  />
                </div>
                <div className=\"relative h-48 rounded-2xl overflow-hidden group\">
                  <img
                    src=\"https://images.unsplash.com/photo-1585937421612-70a008356fbe?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwxfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\"
                    alt=\"Indian Cuisine\"
                    className=\"w-full h-full object-cover group-hover:scale-110 transition-transform duration-500\"
                  />
                </div>
              </div>
              <div className=\"space-y-4 mt-8\">
                <div className=\"relative h-48 rounded-2xl overflow-hidden group\">
                  <img
                    src=\"https://images.unsplash.com/photo-1625398407796-82650a8c135f?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwzfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\"
                    alt=\"Delicious Food\"
                    className=\"w-full h-full object-cover group-hover:scale-110 transition-transform duration-500\"
                  />
                </div>
                <div className=\"relative h-64 rounded-2xl overflow-hidden group\">
                  <img
                    src=\"https://images.unsplash.com/photo-1589302168068-964664d93dc0?crop=entropy&cs=srgb&fm=jpg&ixid=M3w3NDk1NzZ8MHwxfHNlYXJjaHwyfHxpbmRpYW4lMjBmb29kfGVufDB8fHx8MTc3NDgxNTgwOXww&ixlib=rb-4.1.0&q=85\"
                    alt=\"Signature Dishes\"
                    className=\"w-full h-full object-cover group-hover:scale-110 transition-transform duration-500\"
                  />
                </div>
              </div>
            </div>
            {/* Decorative Element */}
            <div className=\"absolute -bottom-6 -right-6 w-32 h-32 bg-red-600 rounded-full blur-3xl opacity-20\"></div>
          </div>

          {/* Content */}
          <div>
            <div className=\"inline-block\">
              <span className=\"text-red-600 font-semibold text-sm uppercase tracking-wider\">About Us</span>
              <div className=\"h-1 w-20 bg-red-600 mt-2\"></div>
            </div>

            <h2 className=\"text-4xl md:text-5xl font-bold text-gray-900 mt-4 mb-6\">
              Welcome to The Caveland Restaurant
            </h2>

            <p className=\"text-gray-600 text-lg leading-relaxed mb-6\">
              Located in the heart of Jaipur, The Caveland Restaurant offers an unforgettable dining experience combining authentic Indian flavors with modern culinary techniques. Our commitment to excellence is reflected in every dish we serve.
            </p>

            <p className=\"text-gray-600 leading-relaxed mb-8\">
              Whether you're here for a family celebration, business lunch, or romantic dinner, our elegant ambiance and attentive service create the perfect atmosphere for any occasion.
            </p>

            {/* Feature Cards */}
            <div className=\"grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8\">
              {features.map((feature, index) => (
                <div
                  key={index}
                  className=\"bg-white rounded-lg p-4 shadow-sm hover:shadow-md transition-shadow duration-300\"
                >
                  <feature.icon className=\"w-8 h-8 text-red-600 mb-2\" />
                  <h4 className=\"font-semibold text-gray-900 mb-1\">{feature.title}</h4>
                  <p className=\"text-sm text-gray-600\">{feature.description}</p>
                </div>
              ))}
            </div>

            {/* Highlights */}
            <div className=\"grid grid-cols-2 gap-3\">
              {highlights.map((highlight, index) => (
                <div key={index} className=\"flex items-center space-x-2\">
                  <div className=\"w-5 h-5 bg-red-100 rounded-full flex items-center justify-center flex-shrink-0\">
                    <Check className=\"w-3 h-3 text-red-600\" />
                  </div>
                  <span className=\"text-gray-700 text-sm\">{highlight}</span>
                </div>
              ))}
            </div>
          </div>
        </div>
      </div>
    </section>
  );
};
"
Observation: Create successful: /app/frontend/src/components/About.jsx
menu.jsx

Action: file_editor create /app/frontend/src/components/Menu.jsx --file-text "import React, { useState } from 'react';
import { Leaf, Flame, Star } from 'lucide-react';
import { Tabs, TabsContent, TabsList, TabsTrigger } from './ui/tabs';
import { Badge } from './ui/badge';
import { menuCategories } from '../mockData';

export const Menu = () => {
  const [selectedCategory, setSelectedCategory] = useState(menuCategories[0].id);

  return (
    <section id=\"menu\" className=\"py-20 bg-white\">
      <div className=\"container mx-auto px-4\">
        {/* Section Header */}
        <div className=\"text-center max-w-2xl mx-auto mb-12\">
          <div className=\"inline-block\">
            <span className=\"text-red-600 font-semibold text-sm uppercase tracking-wider\">Our Menu</span>
            <div className=\"h-1 w-20 bg-red-600 mt-2 mx-auto\"></div>
          </div>
          <h2 className=\"text-4xl md:text-5xl font-bold text-gray-900 mt-4 mb-4\">
            Discover Our Delicious Menu
          </h2>
          <p className=\"text-gray-600 text-lg\">
            Explore our carefully curated selection of authentic Indian dishes, prepared with the finest ingredients
          </p>
        </div>

        {/* Menu Tabs */}
        <Tabs defaultValue=\"1\" className=\"w-full\">
          <TabsList className=\"flex flex-wrap justify-center gap-2 mb-10 bg-transparent h-auto\">
            {menuCategories.map((category) => (
              <TabsTrigger
                key={category.id}
                value={category.id.toString()}
                onClick={() => setSelectedCategory(category.id)}
                className=\"data-[state=active]:bg-red-600 data-[state=active]:text-white px-6 py-3 rounded-full text-gray-700 hover:bg-gray-100 transition-colors\"
              >
                {category.name}
              </TabsTrigger>
            ))}
          </TabsList>

          {menuCategories.map((category) => (
            <TabsContent key={category.id} value={category.id.toString()}>
              <div className=\"grid grid-cols-1 md:grid-cols-2 gap-6\">
                {category.items.map((item) => (
                  <div
                    key={item.id}
                    className=\"bg-white border border-gray-200 rounded-xl overflow-hidden hover:shadow-lg transition-all duration-300 group\"
                  >
                    <div className=\"flex\">
                      {/* Image */}
                      {item.image && (
                        <div className=\"w-32 h-32 flex-shrink-0 overflow-hidden\">
                          <img
                            src={item.image}
                            alt={item.name}
                            className=\"w-full h-full object-cover group-hover:scale-110 transition-transform duration-500\"
                          />
                        </div>
                      )}

                      {/* Content */}
                      <div className=\"flex-1 p-4 flex flex-col justify-between\">
                        <div>
                          <div className=\"flex items-start justify-between mb-2\">
                            <div className=\"flex-1\">
                              <div className=\"flex items-center space-x-2 mb-1\">
                                <h3 className=\"font-semibold text-gray-900 text-lg group-hover:text-red-600 transition-colors\">
                                  {item.name}
                                </h3>
                                {item.veg && (
                                  <Leaf className=\"w-4 h-4 text-green-600\" />
                                )}
                                {!item.veg && (
                                  <Flame className=\"w-4 h-4 text-red-600\" />
                                )}
                              </div>
                              {item.popular && (
                                <Badge className=\"bg-red-100 text-red-700 hover:bg-red-100 text-xs\">
                                  <Star className=\"w-3 h-3 mr-1\" />
                                  Popular
                                </Badge>
                              )}
                            </div>
                            <span className=\"text-red-600 font-bold text-xl ml-2\">
                              {item.price}
                            </span>
                          </div>
                          <p className=\"text-gray-600 text-sm leading-relaxed\">
                            {item.description}
                          </p>
                        </div>
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            </TabsContent>
          ))}
        </Tabs>

        {/* Bottom CTA */}
        <div className=\"text-center mt-12\">
          <div className=\"inline-block bg-gray-50 rounded-2xl px-8 py-6 border border-gray-200\">
            <p className=\"text-gray-700 mb-2\">
              Can't find what you're looking for?
            </p>
            <p className=\"text-sm text-gray-600\">
              Call us at <span className=\"font-semibold text-red-600\">+91 141 XXX XXXX</span> for special requests
            </p>
          </div>
        </div>
      </div>
    </section>
  );
};
"
Observation: Create successful: /app/frontend/src/components/Menu.jsx

Action: file_editor create /app/frontend/src/components/Gallery.jsx --file-text "import React, { useState } from 'react';
import { ZoomIn } from 'lucide-react';
import { Dialog, DialogContent } from './ui/dialog';
import { galleryImages } from '../mockData';

export const Gallery = () => {
  const [selectedImage, setSelectedImage] = useState(null);

  return (
    <section id=\"gallery\" className=\"py-20 bg-gradient-to-b from-gray-50 to-white\">
      <div className=\"container mx-auto px-4\">
        {/* Section Header */}
        <div className=\"text-center max-w-2xl mx-auto mb-12\">
          <div className=\"inline-block\">
            <span className=\"text-red-600 font-semibold text-sm uppercase tracking-wider\">Gallery</span>
            <div className=\"h-1 w-20 bg-red-600 mt-2 mx-auto\"></div>
          </div>
          <h2 className=\"text-4xl md:text-5xl font-bold text-gray-900 mt-4 mb-4\">
            A Visual Feast
          </h2>
          <p className=\"text-gray-600 text-lg\">
            Take a glimpse at our exquisite dishes and elegant dining atmosphere
          </p>
        </div>

        {/* Gallery Grid */}
        <div className=\"grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6\">
          {galleryImages.map((image, index) => (
            <div
              key={image.id}
              className=\"relative group cursor-pointer overflow-hidden rounded-xl aspect-square\"
              onClick={() => setSelectedImage(image)}
              style={{
                animationDelay: `${index * 100}ms`
              }}
            >
              {/* Image */}
              <img
                src={image.url}
                alt={image.alt}
                className=\"w-full h-full object-cover transition-transform duration-500 group-hover:scale-110\"
              />

              {/* Overlay */}
              <div className=\"absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300\">
                <div className=\"absolute inset-0 flex flex-col items-center justify-center\">
                  <ZoomIn className=\"w-12 h-12 text-white mb-2 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300\" />
                  <p className=\"text-white font-medium transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300 delay-75\">
                    {image.alt}
                  </p>
                </div>
              </div>

              {/* Border Animation */}
              <div className=\"absolute inset-0 border-2 border-red-600 opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-xl\"></div>
            </div>
          ))}
        </div>

        {/* Image Modal */}
        <Dialog open={!!selectedImage} onOpenChange={() => setSelectedImage(null)}>
          <DialogContent className=\"max-w-4xl p-0 bg-transparent border-0\">
            {selectedImage && (
              <div className=\"relative\">
                <img
                  src={selectedImage.url}
                  alt={selectedImage.alt}
                  className=\"w-full h-auto rounded-lg\"
                />
                <div className=\"absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-6 rounded-b-lg\">
                  <p className=\"text-white text-xl font-semibold\">{selectedImage.alt}</p>
                </div>
              </div>
            )}
          </DialogContent>
        </Dialog>
      </div>
    </section>
  );
};
"
Observation: Create successful: /app/frontend/src/components/Gallery.jsx

Action: file_editor create /app/frontend/src/components/SpecialOffers.jsx --file-text "import React from 'react';
import { Clock, Calendar, Gift, Sparkles } from 'lucide-react';
import { specialOffers } from '../mockData';

export const SpecialOffers = () => {
  const getIcon = (index) => {
    const icons = [Clock, Calendar, Gift];
    const Icon = icons[index] || Sparkles;
    return Icon;
  };

  return (
    <section id=\"offers\" className=\"py-20 bg-gradient-to-br from-red-600 to-red-700 relative overflow-hidden\">
      {/* Decorative Elements */}
      <div className=\"absolute top-0 right-0 w-96 h-96 bg-red-500 rounded-full blur-3xl opacity-30\"></div>
      <div className=\"absolute bottom-0 left-0 w-96 h-96 bg-red-800 rounded-full blur-3xl opacity-30\"></div>

      <div className=\"container mx-auto px-4 relative z-10\">
        {/* Section Header */}
        <div className=\"text-center max-w-2xl mx-auto mb-12\">
          <div className=\"inline-block\">
            <span className=\"text-red-100 font-semibold text-sm uppercase tracking-wider\">Special Offers</span>
            <div className=\"h-1 w-20 bg-white mt-2 mx-auto\"></div>
          </div>
          <h2 className=\"text-4xl md:text-5xl font-bold text-white mt-4 mb-4\">
            Exclusive Deals Just for You
          </h2>
          <p className=\"text-red-100 text-lg\">
            Take advantage of our limited-time offers and special promotions
          </p>
        </div>

        {/* Offers Grid */}
        <div className=\"grid grid-cols-1 md:grid-cols-3 gap-8\">
          {specialOffers.map((offer, index) => {
            const Icon = getIcon(index);
            return (
              <div
                key={offer.id}
                className=\"bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-8 hover:bg-white/15 hover:scale-105 transition-all duration-300 group\"
              >
                {/* Icon */}
                <div className=\"w-16 h-16 bg-white rounded-full flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300\">
                  <Icon className=\"w-8 h-8 text-red-600\" />
                </div>

                {/* Content */}
                <h3 className=\"text-2xl font-bold text-white mb-3\">{offer.title}</h3>
                <p className=\"text-red-100 mb-4 leading-relaxed\">{offer.description}</p>

                {/* Details */}
                <div className=\"space-y-2\">
                  {offer.time && (
                    <div className=\"flex items-center space-x-2 text-white\">
                      <Clock className=\"w-4 h-4\" />
                      <span className=\"text-sm font-medium\">{offer.time}</span>
                    </div>
                  )}
                  <div className=\"flex items-center space-x-2 text-white\">
                    <Calendar className=\"w-4 h-4\" />
                    <span className=\"text-sm font-medium\">{offer.days}</span>
                  </div>
                </div>

                {/* Price/Discount Badge */}
                {offer.discount && (
                  <div className=\"mt-6 inline-block bg-white text-red-600 font-bold text-2xl px-6 py-3 rounded-full\">
                    {offer.discount}
                  </div>
                )}
                {offer.price && (
                  <div className=\"mt-6 inline-block bg-white text-red-600 font-bold text-2xl px-6 py-3 rounded-full\">
                    {offer.price}
                  </div>
                )}
              </div>
            );
          })}
        </div>

        {/* Bottom Note */}
        <div className=\"text-center mt-12\">
          <div className=\"inline-block bg-white/10 backdrop-blur-md border border-white/20 rounded-xl px-6 py-4\">
            <p className=\"text-white text-sm\">
              <Sparkles className=\"w-4 h-4 inline mr-2\" />
              Terms and conditions apply. Please contact us for more details.
            </p>
          </div>
        </div>
      </div>
    </section>
  );
};
"
Observation: Create successful: /app/frontend/src/components/SpecialOffers.jsx

Action: file_editor create /app/frontend/src/components/Contact.jsx --file-text "import React from 'react';
import { MapPin, Phone, Mail, Clock, Send } from 'lucide-react';
import { restaurantInfo } from '../mockData';
import { Button } from './ui/button';
import { Input } from './ui/input';
import { Label } from './ui/label';

export const Contact = () => {
  const handleMessageSubmit = (e) => {
    e.preventDefault();
    console.log('Message sent');
  };

  return (
    <section id=\"contact\" className=\"py-20 bg-gradient-to-b from-gray-50 to-white\">
      <div className=\"container mx-auto px-4\">
        {/* Section Header */}
        <div className=\"text-center max-w-2xl mx-auto mb-12\">
          <div className=\"inline-block\">
            <span className=\"text-red-600 font-semibold text-sm uppercase tracking-wider\">Get in Touch</span>
            <div className=\"h-1 w-20 bg-red-600 mt-2 mx-auto\"></div>
          </div>
          <h2 className=\"text-4xl md:text-5xl font-bold text-gray-900 mt-4 mb-4\">
            Visit Us Today
          </h2>
          <p className=\"text-gray-600 text-lg\">
            We're here to serve you. Reach out for reservations, inquiries, or just to say hello!
          </p>
        </div>

        <div className=\"grid grid-cols-1 lg:grid-cols-2 gap-12\">
          {/* Contact Information */}
          <div>
            <h3 className=\"text-2xl font-bold text-gray-900 mb-6\">Contact Information</h3>
            
            <div className=\"space-y-6\">
              {/* Address */}
              <div className=\"flex items-start space-x-4 bg-white rounded-xl p-6 shadow-sm border border-gray-200 hover:shadow-md transition-shadow\">
                <div className=\"w-12 h-12 bg-red-100 rounded-full flex items-center justify-center flex-shrink-0\">
                  <MapPin className=\"w-6 h-6 text-red-600\" />
                </div>
                <div>
                  <h4 className=\"font-semibold text-gray-900 mb-2\">Our Location</h4>
                  <p className=\"text-gray-600 leading-relaxed\">{restaurantInfo.address}</p>
                </div>
              </div>

              {/* Phone */}
              <div className=\"flex items-start space-x-4 bg-white rounded-xl p-6 shadow-sm border border-gray-200 hover:shadow-md transition-shadow\">
                <div className=\"w-12 h-12 bg-red-100 rounded-full flex items-center justify-center flex-shrink-0\">
                  <Phone className=\"w-6 h-6 text-red-600\" />
                </div>
                <div>
                  <h4 className=\"font-semibold text-gray-900 mb-2\">Phone Number</h4>
                  <p className=\"text-gray-600\">{restaurantInfo.phone}</p>
                  <p className=\"text-sm text-gray-500 mt-1\">Available during opening hours</p>
                </div>
              </div>

              {/* Email */}
              <div className=\"flex items-start space-x-4 bg-white rounded-xl p-6 shadow-sm border border-gray-200 hover:shadow-md transition-shadow\">
                <div className=\"w-12 h-12 bg-red-100 rounded-full flex items-center justify-center flex-shrink-0\">
                  <Mail className=\"w-6 h-6 text-red-600\" />
                </div>
                <div>
                  <h4 className=\"font-semibold text-gray-900 mb-2\">Email Address</h4>
                  <p className=\"text-gray-600\">{restaurantInfo.email}</p>
                  <p className=\"text-sm text-gray-500 mt-1\">We'll respond within 24 hours</p>
                </div>
              </div>

              {/* Hours */}
              <div className=\"flex items-start space-x-4 bg-white rounded-xl p-6 shadow-sm border border-gray-200 hover:shadow-md transition-shadow\">
                <div className=\"w-12 h-12 bg-red-100 rounded-full flex items-center justify-center flex-shrink-0\">
                  <Clock className=\"w-6 h-6 text-red-600\" />
                </div>
                <div>
                  <h4 className=\"font-semibold text-gray-900 mb-2\">Opening Hours</h4>
                  <div className=\"space-y-1\">
                    <div className=\"flex justify-between text-gray-600\">
                      <span>Monday - Sunday</span>
                      <span className=\"font-medium\">{restaurantInfo.hours.weekdays}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          {/* Quick Message Form */}
          <div>
            <div className=\"bg-white rounded-2xl p-8 shadow-lg border border-gray-200\">
              <h3 className=\"text-2xl font-bold text-gray-900 mb-6\">Send Us a Message</h3>
              
              <form onSubmit={handleMessageSubmit} className=\"space-y-5\">
                <div>
                  <Label htmlFor=\"contact-name\" className=\"text-gray-700 mb-2 block\">
                    Your Name
                  </Label>
                  <Input
                    id=\"contact-name\"
                    type=\"text\"
                    placeholder=\"John Doe\"
                    className=\"h-12\"
                  />
                </div>

                <div>
                  <Label htmlFor=\"contact-email\" className=\"text-gray-700 mb-2 block\">
                    Email Address
                  </Label>
                  <Input
                    id=\"contact-email\"
                    type=\"email\"
                    placeholder=\"your.email@example.com\"
                    className=\"h-12\"
                  />
                </div>

                <div>
                  <Label htmlFor=\"contact-message\" className=\"text-gray-700 mb-2 block\">
                    Message
                  </Label>
                  <textarea
                    id=\"contact-message\"
                    rows=\"5\"
                    placeholder=\"Write your message here...\"
                    className=\"w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-red-600 resize-none\"
                  ></textarea>
                </div>

                <Button
                  type=\"submit\"
                  className=\"w-full bg-red-600 hover:bg-red-700 text-white h-12 text-lg font-semibold\"
                >
                  <Send className=\"w-5 h-5 mr-2\" />
                  Send Message
                </Button>
              </form>
            </div>

            {/* Map placeholder */}
            <div className=\"mt-6 rounded-2xl overflow-hidden shadow-lg border border-gray-200 h-64 bg-gray-200\">
              <iframe
                src=\"https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3559.1234567890!2d75.8123456!3d26.8468910!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMjbCsDUwJzQ4LjgiTiA3NcKwNDgnNDQuNCJF!5e0!3m2!1sen!2sin!4v1234567890\"
                width=\"100%\"
                height=\"100%\"
                style={{ border: 0 }}
                allowFullScreen=\"\"
                loading=\"lazy\"
                title=\"The Caveland Restaurant Location\"
              ></iframe>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
};
"
Observation: Create successful: /app/frontend/src/components/Contact.jsx

Action: file_editor str_replace /app/frontend/src/App.js --old-str "import { useEffect } from \"react\";
import \"./App.css\";
import { BrowserRouter, Routes, Route } from \"react-router-dom\";
import axios from \"axios\";

const BACKEND_URL = process.env.REACT_APP_BACKEND_URL;
const API = `${BACKEND_URL}/api`;

const Home = () => {
  const helloWorldApi = async () => {
    try {
      const response = await axios.get(`${API}/`);
      console.log(response.data.message);
    } catch (e) {
      console.error(e, `errored out requesting / api`);
    }
  };

  useEffect(() => {
    helloWorldApi();
  }, []);

  return (
    <div>
      <header className=\"App-header\">
        <a
          className=\"App-link\"
          href=\"https://emergent.sh\"
          target=\"_blank\"
          rel=\"noopener noreferrer\"
        >
          <img src=\"https://avatars.githubusercontent.com/in/1201222?s=120&u=2686cf91179bbafbc7a71bfbc43004cf9ae1acea&v=4\" />
        </a>
        <p className=\"mt-5\">Building something incredible ~!</p>
      </header>
    </div>
  );
};

function App() {
  return (
    <div className=\"App\">
      <BrowserRouter>
        <Routes>
          <Route path=\"/\" element={<Home />}>
            <Route index element={<Home />} />
          </Route>
        </Routes>
      </BrowserRouter>
    </div>
  );
}

export default App;" --new-str "import React from \"react\";
import \"./App.css\";
import { Header } from \"./components/Header\";
import { Hero } from \"./components/Hero\";
import { About } from \"./components/About\";
import { Menu } from \"./components/Menu\";
import { Gallery } from \"./components/Gallery\";
import { SpecialOffers } from \"./components/SpecialOffers\";
import { Reservation } from \"./components/Reservation\";
import { Contact } from \"./components/Contact\";
import { Footer } from \"./components/Footer\";
import { Toaster } from \"./components/ui/sonner\";

function App() {
  return (
    <div className=\"App\">
      <Header />
      <main>
        <Hero />
        <About />
        <Menu />
        <Gallery />
        <SpecialOffers />
        <Reservation />
        <Contact />
      </main>
      <Footer />
      <Toaster position=\"top-right\" />
    </div>
  );
}

export default App;"
Observation: String replacement failed: No replacement was performed, `old_str` did not appear verbatim in /app/frontend/src/App.js.

Action: file_editor str_replace /app/frontend/src/App.js --old-str "import { useEffect } from \"react\";
import \"./App.css\";
import { BrowserRouter, Routes, Route } from \"react-router-dom\";
import axios from \"axios\";

const BACKEND_URL = process.env.REACT_APP_BACKEND_URL;
const API = `${BACKEND_URL}/api`;

const Home = () => {
  const helloWorldApi = async () => {
    try {
      const response = await axios.get(`${API}/`);
      console.log(response.data.message);
    } catch (e) {
      console.error(e, `errored out requesting / api`);
    }
  };

  useEffect(() => {
    helloWorldApi();
  }, []);

  return (
    <div>
      <header className=\"App-header\">
        <a
          className=\"App-link\"
          href=\"https://emergent.sh\"
          target=\"_blank\"
          rel=\"noopener noreferrer\"
        >
          <img src=\"https://avatars.githubusercontent.com/in/1201222?s=120&u=2686cf91179bbafbc7a71bfbc43004cf9ae1acea&v=4\" />
        </a>
        <p className=\"mt-5\">Building something incredible ~!</p>
      </header>
    </div>
  );
};

function App() {
  return (
    <div className=\"App\">
      <BrowserRouter>
        <Routes>
          <Route path=\"/\" element={<Home />}>
            <Route index element={<Home />} />
          </Route>
        </Routes>
      </BrowserRouter>
    </div>
  );
}

export default App;" --new-str "import React from \"react\";
import \"./App.css\";
import { Header } from \"./components/Header\";
import { Hero } from \"./components/Hero\";
import { About } from \"./components/About\";
import { Menu } from \"./components/Menu\";
import { Gallery } from \"./components/Gallery\";
import { SpecialOffers } from \"./components/SpecialOffers\";
import { Reservation } from \"./components/Reservation\";
import { Contact } from \"./components/Contact\";
import { Footer } from \"./components/Footer\";
import { Toaster } from \"./components/ui/sonner\";

function App() {
  return (
    <div className=\"App\">
      <Header />
      <main>
        <Hero />
        <About />
        <Menu />
        <Gallery />
        <SpecialOffers />
        <Reservation />
        <Contact />
      </main>
      <Footer />
      <Toaster position=\"top-right\" />
    </div>
  );
}

export default App;"
Observation: String replacement failed: No replacement was performed, `old_str` did not appear verbatim in /app/frontend/src/App.js.

Action: file_editor view /app/frontend/src/App.js
Observation: [Showing lines 1-55 of 55 total] /app/frontend/src/App.js:
1|import { useEffect } from "react";
2|import "@/App.css";
3|import { BrowserRouter, Routes, Route } from "react-router-dom";
4|import axios from "axios";
5|
6|const BACKEND_URL = process.env.REACT_APP_BACKEND_URL;
7|const API = `${BACKEND_URL}/api`;
8|
9|const Home = () => {
10|  const helloWorldApi = async () => {
11|    try {
12|      const response = await axios.get(`${API}/`);
13|      console.log(response.data.message);
14|    } catch (e) {
15|      console.error(e, `errored out requesting / api`);
16|    }
17|  };
18|
19|  useEffect(() => {
20|    helloWorldApi();
21|  }, []);
22|
23|  return (
24|    <div>
25|      <header className="App-header">
26|        <a
27|          className="App-link"
28|          href="https://emergent.sh"
29|          target="_blank"
30|          rel="noopener noreferrer"
31|        >
32|          <img src="https://avatars.githubusercontent.com/in/1201222?s=120&u=2686cf91179bbafbc7a71bfbc43004cf9ae1acea&v=4" />
33|        </a>
34|        <p className="mt-5">Building something incredible ~!</p>
35|      </header>
36|    </div>
37|  );
38|};
39|
40|function App() {
41|  return (
42|    <div className="App">
43|      <BrowserRouter>
44|        <Routes>
45|          <Route path="/" element={<Home />}>
46|            <Route index element={<Home />} />
47|          </Route>
48|        </Routes>
49|      </BrowserRouter>
50|    </div>
51|  );
52|}
53|
54|export default App;
55|
[End of file]

Action: file_editor str_replace /app/frontend/src/App.js --old-str "import { useEffect } from \"react\";
import \"@/App.css\";
import { BrowserRouter, Routes, Route } from \"react-router-dom\";
import axios from \"axios\";

const BACKEND_URL = process.env.REACT_APP_BACKEND_URL;
const API = `${BACKEND_URL}/api`;

const Home = () => {
  const helloWorldApi = async () => {
    try {
      const response = await axios.get(`${API}/`);
      console.log(response.data.message);
    } catch (e) {
      console.error(e, `errored out requesting / api`);
    }
  };

  useEffect(() => {
    helloWorldApi();
  }, []);

  return (
    <div>
      <header className=\"App-header\">
        <a
          className=\"App-link\"
          href=\"https://emergent.sh\"
          target=\"_blank\"
          rel=\"noopener noreferrer\"
        >
          <img src=\"https://avatars.githubusercontent.com/in/1201222?s=120&u=2686cf91179bbafbc7a71bfbc43004cf9ae1acea&v=4\" />
        </a>
        <p className=\"mt-5\">Building something incredible ~!</p>
      </header>
    </div>
  );
};

function App() {
  return (
    <div className=\"App\">
      <BrowserRouter>
        <Routes>
          <Route path=\"/\" element={<Home />}>
            <Route index element={<Home />} />
          </Route>
        </Routes>
      </BrowserRouter>
    </div>
  );
}

export default App;" --new-str "import React from \"react\";
import \"@/App.css\";
import { Header } from \"@/components/Header\";
import { Hero } from \"@/components/Hero\";
import { About } from \"@/components/About\";
import { Menu } from \"@/components/Menu\";
import { Gallery } from \"@/components/Gallery\";
import { SpecialOffers } from \"@/components/SpecialOffers\";
import { Reservation } from \"@/components/Reservation\";
import { Contact } from \"@/components/Contact\";
import { Footer } from \"@/components/Footer\";
import { Toaster } from \"@/components/ui/sonner\";

function App() {
  return (
    <div className=\"App\">
      <Header />
      <main>
        <Hero />
        <About />
        <Menu />
        <Gallery />
        <SpecialOffers />
        <Reservation />
        <Contact />
      </main>
      <Footer />
      <Toaster position=\"top-right\" />
    </div>
  );
}

export default App;
"
Observation: Edit was successful.

Action: file_editor str_replace /app/frontend/src/App.css --old-str ".App-logo {
    height: 40vmin;
    pointer-events: none;
}

@media (prefers-reduced-motion: no-preference) {
    .App-logo {
        animation: App-logo-spin infinite 20s linear;
    }
}

.App-header {
    background-color: #0f0f10;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: calc(10px + 2vmin);
    color: white;
}

.App-link {
    color: #61dafb;
}

@keyframes App-logo-spin {
    from {
        transform: rotate(0deg);
    }
    to {
        transform: rotate(360deg);
    }
}" --new-str ".App-logo {
    height: 40vmin;
    pointer-events: none;
}

@media (prefers-reduced-motion: no-preference) {
    .App-logo {
        animation: App-logo-spin infinite 20s linear;
    }
}

.App-link {
    color: #dc2626;
}

@keyframes App-logo-spin {
    from {
        transform: rotate(0deg);
    }
    to {
        transform: rotate(360deg);
    }
}

/* Smooth scroll behavior */
html {
    scroll-behavior: smooth;
}

/* Custom scrollbar */
::-webkit-scrollbar {
    width: 10px;
}

::-webkit-scrollbar-track {
    background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
    background: #dc2626;
    border-radius: 5px;
}

::-webkit-scrollbar-thumb:hover {
    background: #b91c1c;
}"
Observation: Edit was successful.
