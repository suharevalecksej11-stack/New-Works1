<script setup>
import { ref, computed } from 'vue'
import ProductTile from './Comp.vue'

const cartCount = ref(0)
const quantity = ref(1)
const currentSlide = ref(0)
const selectedColorIndex = ref(0)
const activeDemoIndex = ref(0)

const demoProducts = [
  {
    id: 1,
    category: 'Lighting',
    name: 'Karl-Johan Portable Table Lamp',
    designer: 'by Signe Hytte',
    price: 130,
    shortDesc:
      'Karl-Johan Portable brings a soft, atmospheric glow to both indoor and outdoor spaces. Inspired by natural forms, its compact body and durable material make it easy to carry from a quiet corner at home to a terrace or garden setting.',
    fullDesc:
      'Designed with tactile simplicity in mind, the Karl-Johan Portable lamp pairs an impact-resistant opal diffuser with a weighted base available in earthy tones. Equipped with a three-step touch dimmer underneath the base and a magnetic charging cable, it provides up to 22 hours of warm, glare-free illumination wherever needed.',
    colors: [
      { name: 'Terracotta', hex: '#7c3f2c' },
      { name: 'Ochre', hex: '#a67b3b' },
      { name: 'Charcoal', hex: '#26282a' }
    ],
    images: [
      'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBwgHBgkIBwgKCgkLDRYPDQwMDRsUFRAWIB0iIiAdHx8kKDQsJCYxJx8fLT0tMTU3Ojo6Iys/RD84QzQ5OjcBCgoKDQwNGg8PGjclHyU3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3N//AABEIAOEA4QMBIgACEQEDEQH/xAAbAAEAAgMBAQAAAAAAAAAAAAAAAwQCBQcGAf/EAEIQAQABAgIDCwgIBgIDAAAAAAABAgMEEQUSIQYiMTJBUWGhsdHwBxNicYGRweEUM0VScnOCohVCQ1NUkiPxFiQ1/8QAFQEBAQAAAAAAAAAAAAAAAAAAAAH/xAAWEQEBAQAAAAAAAAAAAAAAAAAAARH/2gAMAwEAAhEDEQA/AO4gAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAChpXSdnR1rWuZ111cSinhnujpeUxekMdpH6y5VRa/tUbIy6eWfaD1eJ0rgsPM03MRb1o4aad9PujgazF7pKdSqnCWaqquSq5siOnKNs9TSW7GqmosgvWd0GO1dWq3arq58pj4p40/iv8AGt++VCiytW7ILP8AHr3+LHvlHd07iP6diinnznPMrs0+P+mP0ekFrD6et1Tlfs10Vcs07Y716zpLB3dlN+nW5qtk9bT/AEX0icJTVxvj3A9IPNW68VgPqLm8/t1ZzGXw9jcaPx9GMpy1dS7HGontjngF0AAAAAAAAAAAAAAABjXVTRTVVVsiIzmWTW7oLs2tFX9Xhryo9kzlPVmDymLv1Y/G3b9We2d7E8lMcEeOXNJap6kNuPGxZtx42AzphNTCOlNSCShPR44ENCegFiuN/wC7mZUx6yvjs6fHCox1fGxhVHq6k7GqPX1gq3aadTixs9ShNdWFu03bfGonP1xyw2cxxqeiVDEUg9HZuU3bVFyni1xFUe1I1egLutgvN/265pj27fi2iAAAAAAAAAAAAAAA0e6qf/RtU896ObkiW8aXdV/8+1+dHZIPOW/HAsUcRBbn0liniAkoTUoqUtMAmoT0ayvTHjJPR7Pcos1a2v7uRnEeMkdVO/4scnJ0M6Y9GP8ASe8GeXjJjMeMn3L0Y93zY1R6PV8wRzG/+SlfhdmN/T3fNRveNnzBa3Ozv8TT+GeTpbto9zv1uJ9VPN0t4gAAAAAAAAAAAAAANVulo19FVVfcqpq4cuXL4tqq6Rs/SMDftRxqqJy4eHk68geNtys08RUtSs25BLSkpRUpaQTU/h6pTUx6PVKCnxsTUR6PUC1Vx+LzfyMoj0f2I6o9Hk+5832Pw/snvUSfp/Yxq1vu/sfP0z/pPexq/DP+nzB8y3/F6oUb/jZC3P8ANvZ4OaO9RxE0+MgbLc5TvMTc564p90Z/FuWt0Fa1NH01cHnKpr9nBHVENkgAAAAAAAAAAAAAAAA8VpCx9F0hftcWnWzp4eCdsduXsfLct1ukwXnbVOLtxvreyvpp+U9stFRILEJKUSSkEtKWmKfEIaZ8bEtM+rqBZr4/F5Oae9lE0/d6p70dU09HBHMa1P3uqO9RL+n9nzYVav3f2R3sJrp+91U97Cqv1dXcD7cq/wCLk2zzR3tfc1rtdNq3x65imNkcs9CxiL1PF5vHMn0Bh/P4irF1U7y3vaM+Wef2R29AN/aoptWqLdPFoiKY9jMEAAAAAAAAAAAAAAAAB5rSWhrlquq7gqde3wzbjhj1c70oDxNNf8tW9qjZMTsmJSxL1V/DWMR9daor6Zp2x7eRTuaDwdXF85b/AA159uYNJFTOK/SXr2gKv6GI9lyPjCL+B4z+9a6+4EVVfZHjhYze9bU7mcd/5N9J+g69r6NMU1+eiIzzmYjLKZ+7PU3tGgsVr0+cvW9TPblnM5dGwFeb3r96KvEanPrckbe9u7ehMHRx/OXfxVd2S7YwuHw/1NmijpiNvvBoMHorEYqvXxMVWbXDlPGq6MuT1vRWrVu1apt26YpoojKIjkhIAAAAAAAAAAAAAAAAAAAAAAAAA5j5Fftz82323HTnMfIr9ufm2+246cUAAAAAAAAAAAAAAAAAAAAAAAAAAAAcx8in25+bb7bjpzmHkT+3PzqO246eUAAAAAAAAAAAAAAAAAAAAAAAAAAAAcw8if25+dR21unuXeRH7e/Ot9tbqJQAAAAAAAAAAAAAAAAAAAAAAAAavH6e0TgK6reL0hh7d2nhtzXE1R7I2to4tuo3F7pf47pDF4HBzew9/EV3aJsXaY2VVTOUxMxOe3bslYOhXN3u52ni4y5X+DD3J+CljfKbubwdmq7dvX9kZxT5qYmqeaM+VzGvQW6a19ZorH/pw81dkSrX9F6cu0at/Q2kKqcspicBc9/FXE1tPJVuz0ToO7pC3pCu5TOMqprtzRGtEZTVnE8077tdLp8oO5+rjXr1NPPNiqeyJcdwm5/SFqvWp0Njtac8s8JcnLp4NjYUaJ01r73RGkquicJciMvXlBhrr1jdluev7KdJ24/Moqo7YhusNiLOKs03sNet3rVXBXbqiqJ9Uw4TTuT3VYqr/i0ViujW1LXv1ph1Hyd6Fx2g9BXMNpKmmi9cxFV3Vpr1tWJppiImY2Z7J4Jnk2pYr1YCAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD//Z',
      'https://svetoria.ua/image/cache/catalog/products/svetoria/AB692-B531-AE023-B088/1-200x200h.jpg.webp',
      'data:image/jpeg;base64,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'
    ],
    specs: [
      { label: 'Light Source', value: 'Integrated LED, 2.5W (replaceable)' },
      { label: 'Brightness & Temp', value: '180 lm / 2700K Warm White' },
      { label: 'Dimming', value: '3-step touch dimmer (100% / 50% / 25%)' },
      { label: 'Battery & Charging', value: 'Up to 22 hours / Magnetic USB cable' },
      { label: 'Materials', value: 'ABS base, PE opal diffuser' },
      { label: 'Dimensions', value: 'H: 23.5 cm x Ø: 19.5 cm' },
      { label: 'IP Rating', value: 'IP65 (Indoor & Outdoor)' }
    ]
  },
  {
    id: 2,
    category: 'Furniture',
    name: 'Mass Coffee Table',
    designer: 'by Lim + Lu',
    price: 790,
    shortDesc:
      'Mass Coffee Table celebrates the honest beauty of solid wood through clean architectural geometry. Its low, grounded silhouette anchors the living space while offering generous surface area for everyday objects.',
    fullDesc:
      'Crafted from FSC-certified solid oak or walnut veneer over a reinforced core, the Mass Coffee Table highlights natural wood grain variations across every surface. A recessed plinth base creates a subtle floating shadow line, while a matte protective lacquer shields the timber from daily wear and spills.',
    colors: [
      { name: 'Walnut', hex: '#6e4e37' },
      { name: 'Natural Oak', hex: '#c8a986' },
      { name: 'Black Ash', hex: '#232323' }
    ],
    images: [
      'https://aplusrstore.com/cdn/shop/files/withoutdraweroak_ed68cc48-a016-41dd-9ea8-9480eb7acf07.jpg?v=1778743052',
      'https://aplusrstore.com/cdn/shop/files/withoutdraweroak_ed68cc48-a016-41dd-9ea8-9480eb7acf07.jpg?v=1778743052',
      'https://aplusrstore.com/cdn/shop/files/withoutdraweroak_ed68cc48-a016-41dd-9ea8-9480eb7acf07.jpg?v=1778743052'
    ],
    specs: [
      { label: 'Dimensions', value: 'H: 33 cm x W: 120 cm x D: 65 cm' },
      { label: 'Materials', value: 'Solid Walnut / Oak veneer with matte lacquer' },
      { label: 'Product Weight', value: '34.5 kg' },
      { label: 'Max Load Capacity', value: '80 kg distributed weight' },
      { label: 'Assembly', value: 'Delivered fully assembled' },
      { label: 'Care Instructions', value: 'Wipe with a damp cloth; avoid harsh chemicals' }
    ]
  },
  {
  id: 3,
      category: 'Lighting',
      name: 'PH 80 Floor Lamp',
      designer: 'by Poul Henningsen',
      price: 1150,
      shortDesc:
        'PH 80 Floor Lamp embodies Danish lighting heritage through Poul Henningsen’s iconic three-shade system. Its sculptural silhouette delivers 100% glare-free, diffused illumination that adds warmth and architectural elegance to any interior.',
      fullDesc:
        'Originally created in 1974 to commemorate the 80th anniversary of Poul Henningsen’s birth, the PH 80 features high-pressure molded white opal acrylic shades designed on a logarithmic spiral to direct light comfortably downward and outward. Paired with a sleek powder-coated steel stand and a durable ABS base, it provides balanced ambient lighting for living rooms and reading corners.',
      colors: [
        { name: 'Black / White Opal', hex: '#1c1c1c' },
        { name: 'White / White Opal', hex: '#f4f4f4' },
        { name: 'High Lustre Chrome', hex: '#d1d5db' }
      ],
      images: [
        'https://www.montreallighting.com/cdn/shop/products/louis-poulsen-ph80-floor-lamp-10000157285-montreal-lighting-and-hardware-1.webp?v=1738949486&width=600',
        'https://www.montreallighting.com/cdn/shop/products/louis-poulsen-ph80-floor-lamp-10000157285-montreal-lighting-and-hardware-1.webp?v=1738949486&width=600',
        'https://www.montreallighting.com/cdn/shop/products/louis-poulsen-ph80-floor-lamp-10000157285-montreal-lighting-and-hardware-1.webp?v=1738949486&width=600'
      ],
      specs: [
        { label: 'Dimensions', value: 'H: 131.5 cm x Ø: 55 cm (Base Ø: 32 cm)' },
        { label: 'Materials', value: 'White opal acrylic shades, polycarbonate reflector, powder-coated steel stand, ABS base' },
        { label: 'Product Weight', value: '7.5 kg' },
        { label: 'Light Source', value: '1x 70W E27 (2.6 m cord with on/off foot switch)' },
        { label: 'Assembly', value: 'Minimal assembly required' },
        { label: 'Care Instructions', value: 'Wipe with a soft damp cloth; avoid abrasive cleaners' }
      ]
    },
  {
  id: 4,
      category: 'Lighting',
      name: 'Double Round Light',
      designer: 'by Marcel Wanders',
      price: 580,
      shortDesc:
        'Double Round Light turns the classic table lamp silhouette into a glowing, sculptural totem. Fully wrapped in translucent white fabric from base to shade, it diffuses a warm, atmospheric illumination across the room.',
      fullDesc:
        'Designed by Marcel Wanders for Moooi, the Double Round Light unites a cylindrical base and an oversized drum shade within a single continuous textile skin. Supported by delicate wire feet that lift the structure lightly off the surface, both the upper shade and base glow softly from within to create an inviting, serene ambiance.',
      colors: [
        { name: 'Pure White', hex: '#f5f5f7' },
        { name: 'Warm Ivory', hex: '#eae6df' }
      ],
      images: [
        'data:image/jpeg;base64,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',
        'data:image/jpeg;base64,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',
        'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBwgHBgkIBwgKCgkLDRYPDQwMDRsUFRAWIB0iIiAdHx8kKDQsJCYxJx8fLT0tMTU3Ojo6Iys/RD84QzQ5OjcBCgoKDQwNGg8PGjclHyU3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3N//AABEIAPEAwAMBIgACEQEDEQH/xAAaAAADAQEBAQAAAAAAAAAAAAAAAgMEAQUH/8QAORAAAwABAQMKBQICCwAAAAAAAAECAwQRMnEFEjEzQVFSgZGSIUJywdEiYRVDExRTVFVigqGx0vD/xAAVAQEBAAAAAAAAAAAAAAAAAAAAAf/EABQRAQAAAAAAAAAAAAAAAAAAAAD/2gAMAwEAAhEDEQA/APtmTLzXsU7Sbz12Sgzr9fkTIHefJ+yFeoyfsvIVnGB16jN3r0Feo1HiXtOMVgdep1HjS/0iVqtR2WvajjEYHXrNV2XHsEet1i+efYhaEYDvX67+1x+wV6/XePH7BGIyiv8AEdcvnxew5/Edd48fsIsANC5R13jx+wZcoazx4/YZUOgNK12s8ePZ9BSdbqu2p9plkpJBqWs1Ha49B51eZ+D0ZmkpIGhanJ0c2UOtRk8KM8lJAss9eFDrNt6URQyA7m3/AEJFc2/6EgBisZisBWKxmKwEoRj0JQCUToehaARiMehGUKB04B1DIVIZIB5KInJREFEUknJSQHkpIiHQDoeREPIBm3/ImUzb/kSAGKxmKwFYrGYrARiUOxKAmxKQ7EYCMVnWcZQrYAwAEx0xEPIDyUknJSAKSUkn8xSSCiHQkjoB0PIiHkAzb/kSLZt/yJMDjFYwrAVisZiMBWTooydAIybHoRgI2KzrFZVcbDaAbQBMeWImNP2CKSVglJSAKoed0RDSQWQ8iIeQHQyFQ8gdz73kSZTNv+RNgcFYzFYCsRjsRgLROijJ0BOidFKJ0ArEGoRhXGgOAB1DSxUhpQRSWVhkkUlgWkaRZGneArJSSclJAdDyJI8gdz73kSZXPveREAFYzFYCsRjsRgKydFGToCTEodk6ClZOmUZOgONnAADqHkRIdAPJWCUlYCLSMhJHQFZKSTkqgGQyFQ8gdz7y4EmVz7y4EmBxis6zjAViMdk2wOMnQ7EoCVk3ulK+5OgpaJ0x2xK3gEbDaAAdTHQiHkCklI3iUFY3giyHQiKICklUSgogHQ8iIZANqN5cCJbUby4ESjjOM6zjIFYjQ7EoBGJQ1CsCV/cmylbwjCpsSx2JQCMDrOAdQ8smmPIFZKYyUlY3gLIeRJ3kUQRSCiJyUQDoeREMgLXjm+nsJvT91FwKMrw5OzY/Mm4yeBm4APOc5F8lryJXVLpi/az1jHley3xIMFZP0/GbXkydZpXTtXkze2LVf5gPNrPPO2E3nx83t6O49JsSmB5v9Yxvv9GJWfH/AOTPRqidUFee9TjfzHFqcfiN7oFVfuBhWfG+/wBrHnNL+V+1m6arxMrNbO8owzl29Evp7mVjJt6Iv2s3TXErL4kRjl06+GK/ay8xmc7VhvzNMs1YdxAYpw5vBs4sqsGTt2eprAogsNdtf7Dzi2dL2lAAAAAAAAAMWbfvizaYc+/fECTYtM6xKZBxsSmdpk6YUtMnTO0yVMDrYJiNhtAtLKwzNLLSwNEMvLM8stIRaWbMXVoxwa8PVoooAAAAAAAAAAAAAGDN1t8WbzBm364gRoSh2JRAlE6ZSiVMKlTI10lKJMDjZxM4wTArLLQzPJeANEGiDNBogItBtxdWjFLNuLq0UOAAAAAAAAAAAAAGDL1lcWbzz8z/AF3xYE6J0OxKIJ0SopROgI2yNFcm6RoKRnQYAUgvDM8l4A0wXgzwXkIvJtxdWjDJuxdVPAocAAAAAAAAAAAAAPOy774s9E83Lv1xYCMShmJRBOidlKJUBHJukaLWSYUjOJDM4gHkvBKS0AWg0QZ4NEsItBuxdVPAwSzfi6qeBQ4AAAAAAAAAAAAAebl364s9I83JvviyCbEodiUBKidFKJ0BKiLRayTQUjQJDNAkA8orBOUVhAVgvBGUWgItJvxdVPAwSb8PVRwKHAAAAAAAAAAAAAW65s7TyI1OPJfN5ynJ8dsN/FeXaj2GtvwZj1XJul1M7MuKXxXQBlbEpjvkXm9RqtRjXdz+cvStoj5L1i3dbzvrwr7bCCbEY9cn8qLovTVxmp+7JPScqL+Tp64ZX/1AWkTpD1puUl06KH9OdfgSsHKC6dBflkj8gLsOpHHh13+H5ffH5Of0Wu/uGb1j8gVlFJIrFyh2aDJ53H5HnByk+jRbPqzT+ANElpM8aTlR/wArTx9WSq+xWeTNdXWaqIXdjxL/AJbYFquYl3dqYW9VPo4s26LNOfTxUbdjXSzHj5Hwpqs9ZM1rty03s4I9HHjnHOyVsRQ4AAAAAAAAAAAAAAAAAAAAAAAcAABnAADoIAA6AAAAAAAAAAAAB//Z'
      ],
      specs: [
        { label: 'Dimensions', value: 'H: 57 cm x Ø: 46 cm' },
        { label: 'Materials', value: 'Powder-coated steel wire frame, white PVC/viscose laminate textile' },
        { label: 'Product Weight', value: '2.4 kg' },
        { label: 'Light Source', value: '2x E27 Max 60W (2.0 m transparent cable with inline switch)' },
        { label: 'Assembly', value: 'Delivered fully assembled' },
        { label: 'Care Instructions', value: 'Dust gently with a dry microfiber cloth or soft brush; avoid moisture' }
      ]
    },
  {
  id: 5,
      category: 'Mirrors & Decor',
      name: 'Ripple Organic Wall Mirror',
      designer: 'by Studio Nord',
      price: 165,
      shortDesc:
        'Ripple Organic Wall Mirror brings fluid, sculptural geometry to modern walls. Its frameless, asymmetrical silhouette softens sharp architectural lines while visually expanding light and space in any room.',
      fullDesc:
        'Crafted from high-definition, copper-free float glass with smoothly polished edges, the Ripple Wall Mirror features an irregular wavy contour inspired by natural water ripples. Reinforced with a shatterproof safety backing and pre-installed hanging hooks, it can be mounted either vertically or horizontally in living rooms, hallways, or bathrooms.',
      colors: [
        { name: 'Clear Silver', hex: '#d8dee2' },
        { name: 'Warm Bronze Tint', hex: '#9e826c' },
        { name: 'Smoked Grey Tint', hex: '#686d71' }
      ],
      images: [
        'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSCH2cYmbe6JNnTZZhZpwj_NiAj42pF5VvNqnU_A0gpHQ&s',
        'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSCH2cYmbe6JNnTZZhZpwj_NiAj42pF5VvNqnU_A0gpHQ&s',
        'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSCH2cYmbe6JNnTZZhZpwj_NiAj42pF5VvNqnU_A0gpHQ&s'
      ],
      specs: [
        { label: 'Dimensions', value: 'H: 100 cm x W: 50 cm x D: 2 cm' },
        { label: 'Materials', value: '4 mm copper-free HD mirror glass with polished edge, MDF backing' },
        { label: 'Product Weight', value: '6.2 kg' },
        { label: 'Mounting', value: 'Vertical or horizontal wall mount (hardware included)' },
        { label: 'Safety Feature', value: 'Shatterproof protective film on back' },
        { label: 'Care Instructions', value: 'Clean with glass cleaner and a lint-free microfiber cloth' }
      ]
    },
{
  id: 6,
      category: 'Lighting',
      name: 'Lantern Globe Table Lamp',
      designer: 'by Anderssen & Voll',
      price: 330,
      shortDesc:
        'Lantern Globe Table Lamp distills the poetic charm of traditional Chinese paper lanterns into a tactile, rippled glass sphere. Resting directly on a minimalist black steel base, it radiates a soft, atmospheric glow.',
      fullDesc:
        'Designed by Norwegian duo Anderssen & Voll for New Works, the Lantern Globe features a mouth-blown frosted opal glass shade with delicate horizontal ribbing that gently diffuses light without glare. Anchored by a low-profile powder-coated steel base, it sits effortlessly on sideboards, bookshelves, and bedside tables.',
      colors: [
        { name: 'Frosted White Opal / Black Base', hex: '#f4f5f6' }
      ],
      images: [
        'https://www.scandinavia-design.fr/shop/183940-large_default/lantern-globe-table-lamp-small-new-works.webp',
        'https://www.scandinavia-design.fr/shop/183940-large_default/lantern-globe-table-lamp-small-new-works.webp',
        'https://www.scandinavia-design.fr/shop/183940-large_default/lantern-globe-table-lamp-small-new-works.webp'
      ],
      specs: [
        { label: 'Dimensions', value: 'H: 22 cm x Ø: 20 cm' },
        { label: 'Materials', value: 'Mouth-blown frosted opal glass, powder-coated steel base' },
        { label: 'Product Weight', value: '1.6 kg' },
        { label: 'Light Source', value: '1x E14 Max 7W LED (1.8 m black PVC cord with inline dimmer)' },
        { label: 'Assembly', value: 'Minimal assembly required (shade placement)' },
        { label: 'Care Instructions', value: 'Wipe with a soft dry or slightly damp cloth; avoid abrasive cleaners' }
      ]
  },
  {
    id: 7,
      category: 'Lighting',
      name: 'Common Table Lamp',
      designer: 'by HAY',
      price: 245,
      shortDesc:
        'Common Table Lamp pairs a slender, minimalist steel stem with an airy, ribbed rice paper shade. Combining classic lantern archetypes with contemporary simplicity, it brings a warm, weightless ambiance to any surface.',
      fullDesc:
        'Conceived as a versatile modular lighting system by HAY, the Common Table Lamp unites a powder-coated steel stem and weighted base with a delicate bamboo-ribbed rice paper shade. Its clean, unobtrusive silhouette casts an omnidirectional, soothing glow ideal for living rooms, studies, and bedrooms.',
      colors: [
        { name: 'Soft Black / Natural Paper', hex: '#232323' },
        { name: 'Signal Red / Natural Paper', hex: '#c83228' },
        { name: 'Grey Terrazzo / Natural Paper', hex: '#9ea0a2' }
      ],
      images: [
        'data:image/jpeg;base64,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',
        'data:image/jpeg;base64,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',
        'data:image/jpeg;base64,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'
      ],
      specs: [
        { label: 'Dimensions', value: 'H: 60 cm x Ø: 42 cm (Base Ø: 22 cm)' },
        { label: 'Materials', value: 'Rice paper, bamboo ribs, powder-coated steel and cast iron base' },
        { label: 'Product Weight', value: '2.9 kg' },
        { label: 'Light Source', value: '1x E27 LED 8–13W, 2700K (2.0 m braided fabric cord with inline switch)' },
        { label: 'Assembly', value: 'Simple tool-free shade assembly' },
        { label: 'Care Instructions', value: 'Dust gently with a dry feather duster or soft brush; keep away from moisture' }
      ]
  },
  {
    id: 8,
      category: 'Lighting',
      name: 'Margin Table Lamp',
      designer: 'by John Astbury',
      price: 495,
      shortDesc:
        'Margin Table Lamp reinterprets the classic tiered luminaire through clean, graphic proportions. Intersecting beige textile shades soften the light while a dark linear steel stem cuts crisply through the silhouette.',
      fullDesc:
        'Designed by John Astbury for New Works, the Margin Table Lamp layers two overlapping cylindrical fabric shades to diffuse warm, glare-free illumination across the room. Contrasted against a matte powder-coated black steel base and central rod with a tactile pull-chain switch, it adds quiet architectural presence to desks and consoles.',
      colors: [
        { name: 'Beige Canvas / Black Steel', hex: '#d8cbb8' }
      ],
      images: [
        'https://newworks.dk',
        'https://newworks.dk',
        'https://newworks.dk'
      ],
      specs: [
        { label: 'Dimensions', value: 'H: 56.5 cm x Ø: 36 cm' },
        { label: 'Materials', value: 'Powder-coated steel frame, woven textile shades' },
        { label: 'Product Weight', value: '2.9 kg' },
        { label: 'Light Source', value: '1x E27 Max 11W LED (2.0 m black textile cord, pull-cord switch)' },
        { label: 'Assembly', value: 'Minimal assembly required' },
        { label: 'Care Instructions', value: 'Clean gently with a dry feather duster or lint roller; avoid water' }
      ]
  },
  {
    id: 9,
      category: 'Lighting',
      name: 'Material Table Lamp',
      designer: 'by Nørgaard & Kechayas',
      price: 485,
      shortDesc:
        'Material Table Lamp highlights the organic warmth of smoked oak set against a slender matte black frame. Featuring a pivoting shade and integrated touch dimmer, it provides focused yet inviting task lighting.',
      fullDesc:
        'Created by Nørgaard & Kechayas for New Works, the Material Table Lamp celebrates raw tactile finishes in a compact, sculptural form. The rotatable smoked oak shade allows you to direct light precisely where needed—from bedside reading to desk work—while a subtle three-stage dimmer on the base lets you tailor brightness effortlessly.',
      colors: [
        { name: 'Smoked Oak', hex: '#543d30' },
        { name: 'Natural Oak', hex: '#c5a47e' },
        { name: 'White Marble', hex: '#ecebe8' },
        { name: 'Terracotta', hex: '#a85a44' },
        { name: 'Grey Concrete', hex: '#8c8e8d' }
      ],
      images: [
        'https://newworks.dk',
        'https://newworks.dk',
        'https://newworks.dk'
      ],
      specs: [
        { label: 'Dimensions', value: 'H: 45 cm x W: 19 cm x D: 25 cm (Shade Ø: 13 cm)' },
        { label: 'Materials', value: 'Smoked oak wood shade, powder-coated steel and aluminum base' },
        { label: 'Product Weight', value: '3.0 kg' },
        { label: 'Light Source', value: '1x E14 Max 7W dimmable LED (1.8 m black PVC cord, 3-step base dimmer)' },
        { label: 'Assembly', value: 'Delivered fully assembled' },
        { label: 'Care Instructions', value: 'Wipe with a soft dry cloth; avoid harsh chemicals or excess moisture' }
      ]

  },
]


const product = computed(() => demoProducts[activeDemoIndex.value])

const totalPrice = computed(() => {
  return product.value.price * quantity.value
})

const similarProducts = [
  {
    id: 11,
    name: 'Brolly Portable Table Lamp',
    price: '€250',
    image: 'data:image/jpeg;base64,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',
    dotColor: '#000000',
    dotBorder: false
  },
  {
    id: 12,
    name: 'Tense Portable Table Lamp',
    price: '€330',
    image: 'data:image/jpeg;base64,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',
    dotColor: '#ffffff',
    dotBorder: true
  },
  {
    id: 13,
    name: 'Kizu Table Lamp',
    price: '€370',
    image: 'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBwgHBgkIBwgKCgkLDRYPDQwMDRsUFRAWIB0iIiAdHx8kKDQsJCYxJx8fLT0tMTU3Ojo6Iys/RD84QzQ5OjcBCgoKDQwNGg8PGjclHyU3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3N//AABEIAOEA4QMBIgACEQEDEQH/xAAcAAEAAgMBAQEAAAAAAAAAAAAAAQQCAwUIBwb/xABFEAABAwAFCQMHCQYHAAAAAAAAAQIDBAUREiETIjEyQVFSYZEGcaEjNmJ0gbGyFDNCU3LB0eHwBxUmQ1SCJCU1ZJKT8f/EABkBAQADAQEAAAAAAAAAAAAAAAABAgQDBf/EACQRAQEAAgEEAgMBAQEAAAAAAAABAhEDBBIxQSEyUWFxFEIT/9oADAMBAAIRAxEAPwD7iAAAAAA1yStjTO6GtaS3hX3AWAVVpDuFDHLycuhG06XAU8tJxeBCzScXgg2aXQUcrJxKRlJOJRs0vgoX5OJepWkrGCJ92Sl3XaLFUbNOwDnNlc5l5siq1dC2k5ST6xRs06AOflJPrFGVk4lGzToAoZeTi8EHyibi8EGzS+CilKk9EySlu+k1Oo2aXAVEpkf8zMtWy1dBbJQAAAAAAAAAAAAANUkbXuztxgtHbz6m12sShCVf5P6TvAhaO7ib0LRAFbIO4kIWGTkWiCEquSk5dSMnJw+JbIUCpck4U6kWScPiW1MSLUqtknD4kWScKdfyLZipHcaVVynCnVfwMfLcKdVLSoQVuVW0q+W9DxMVSb0Oi/iWlMVK3OpmMVVZN9Z0RDBYJHa07+tnuLamKlLnVpjFRtFjyrHazryYriuk7xyUTyrPtN951jrw3e1OX0kAHZyAAAAAAAAAABg7WJQO2BCEpABAggkgAACEsSFMjFSKmIIJIUqlipipkpClVmJipkYqUqYxUxUyUxUovGLfnWfab7zqHMZ8/F9pDpnfg8Vy5fKQAd3IAAAAAAAAAAGDiUJVDBqkVLMEEECSCSAAUEEJDFSSCKmIIJUgrUsVIUlTFSiyDFTJTBStWjFTFTJTBylKszorb1Kb6KKv3fedIpVezNc/etidyfmXDVxTWLhyXeSQAdFAAAAAAAAAAADW7Ndbv95sIVLSKMUUGtc1113s5mVpVbTIWmIAAWkWkWp0KQCCEhCqFUxUrakVTFQYqpVMFUxVQqmDlKWrCqYI10jmsbrL4JvMXOzrrcXLgiJtOhRIMizOxeulScMO6mWXbG5jWtY1rdVEsQzANbOAAAAAAAAAAAAAAAAxc1HNuuK70dHrYt3/AIloEWbTLpWR5N4SUdrs6PMd4dDQ5Jo9Ztrd7cTnZYvLK32kXislIbxE5ZpS5Lab7xCqacqYrKRck9rdaQqldZjBaQ0r3RPasq4wVxXWkx8RLEmm+bjVeehOqkfN8J8eWxzzWmUmdcjba7fsTvUsxVe5+NId/Y3QXY2MjbdjaiJuQ6Y8VvlS8knhpo1GbDnaXrpUs7ADvJJ8Ryt2kAEoAAAAAAAAAAAAAAAAAAAAAGp8UcnzkbXd6H5yuayoNEe+KjRrJSG4LdcqNau5V38kN/a2t1q2hZOF1lImRUavCiaV8URO8/CUR0jqPlJdW3BN9vfpXEx9RzSXtk+W3puDunfbqLb+0FZt+pX2L+JWk7VVq3+RByxUxlic1967m9SjM5rnua7Bpi78m7/zx/C27tRWrtVsDO+1fvLlR9qqPlbtexq9qrhLEq2NTm1MVTu6H52Rbr/RWxOScyrM67nfpS+Odl2plxSzT7nQWUJ9HjmoTYnRPRHMkjsVHJsVFLZ8j/Zv2hdV9atqukyf4Olu8kirhHIuhE5OXCzfZzPrh6fHlMpuPL5cLhlqpABdzAAAAAAAAAAAAAAAAAAAAAAAAAAB807ZUh0/aCePWbG1saJ7LbOqqVqI1ua3TZoRdqmmvpb1dVhJhhO5vdYqp9xohk1eqnkZXeeV/b2sMdceM/TrLRmuvOa5U2WIvLcfna1R0VIzZbOnuOr8qdcOLWUl6Vt6zDraWyk0jG2VRpMt1+3f34FSWXV4sTKkSOv77ORWe9v0XZ21MLfaRIvlWmaeSCWOaLBzXI5FTSiotqL4Ho+rqQlLq+jUluiaJsnVEU800h/kndEt08j0R2TW3svVK/7OL4UNnT+3n9X6rrgA1MYAAAAAAAAAAAAAAAAAAAAAAAAAAPkVfp/mNMvbaW/RzcuKmi7qtb+vaWK3dermnt3Uh/xKa72rxHj37V7WH0jU5+Y13LwOVSHOc+9d32IdZ2deOZSbt+6SeHNfdde4ue2zYaJEbcdoN8sXlbzcG8tq6CpSJWtzXYO/W0vIi1SpCXrx6J7IeatUepxfCh50pDsx3F9x6L7IeatUepxfChr4PbF1XiOwADSxgAAAAAAAAAAAAAAAAAAAAAAAAAA+RVnd/flY+sSdLympzHOe127ZvQmuHOir+nudG66tIkS2xVsS8uKexQiu1v0p42W+6vcw12S/pXmVzb22zDDQhzpspmu99qbTquztbBy6bMUt7ylSm595u7HcWRa5b18q5rs1qJo3nPrBLzDpUlL27lpS1Si5PJXfpLp22F453y480rs5v0tB6S7IeatUepxfCh5vnju3j0h2Q81ao9Ti+FDZwMfU7+HYABoZAAAAAAAAAAAAAAAAAAAAAAAAAAKB8qr+lOlrKmRXWo1s77VstXBylB08OSbrslRdKLai9+82V5/qlYo3B3yqT4lOc5W+Ta72nkZZXuu3r4cc7Jr4W5nubddK1Ut27O45tKlc591tntLjqXJksjrx89JTayPOu42/QXYWuvSZv/pSkX/lYlq7ytMmY7noL02o7OT2qhy51/ImI05tL+1nHo/sn5sVR6nF8KHm6kZ0veek+y3m1VXqcXwIa+D2x9T4jqgA0sgAAAAAAAAAAAAAAAAAAAAAAAAAAPi9fLI3tDWd3VSkPXvxU57n5952suhLFtWxDqdoG3q8rNt6y2dyJu0/+lS45r87Yl1VPHy+9/r3MfpP4xa11zc2y3RinKwp0j6N51jsbLE8C7K68y621XLZo3lWaO7nOxdbo2IWVxcqkxya17xx7io92Y3Ovc7bTqUpG+loOLTPnXXbcC2Jk0PXyvuPSfZlP4cqv1SL4UPNr53S3Y7qXksTBLFWw9JdmfNyq/VIvhQ2cPt5/Ub+NuoADQygAAAAAAAAAAAAAAAAAAAAAAAAAA+OV69re0VP50h1uOCYqU5kvMbd1ccfYW6+Z/ENPc7V+Uuw/uUwibee337Dx8/vXu4fTH+NTWXWZubYmwoUyV1/Jual5VVEVLbcOWz8jpvc2LKXvYm05NKfn3rucTFdKUznX7vTu5lKlJkmekujvLFIkdfvXc5cDTKzVc52aiF4i1zbmSfnd56U7LebVVepw/Ah5vpLr2d9HR3npDst5tVV6nD8CGvg9sPVenUABpYwAAAAAAAAAAAAAAAAAAAAAAAAAAfk+0HZGGsZJaTRJMlSH4ua7Fj196Ku/wAD8FWrazqm82m1bTIW6MokSyMXneZaie0+0A4Z9PhldtGHVcmE15fAW1lQHa1NZlNtrkRU5WKVqTTaF/Wwe2RtnvPQb4IZPnImP72opp/d1B/oqN/1N/Ap/mn5dP8AZl+HnajT0Sl0i62mwtsS3BbyKu6xMTp/uGlUnNoNGptJcvBQpEb1VETxPvkUEMKeSiYz7LbDYdJwYud6nPfw+O9l/wBl9KpdIy/aK/RqKlitoySJfcu1FVFVESzctuOw+vQxNhiZFG1GRsRGtamxE0IbQdMcZj4ccs7l5AAWVAAAAAAAAAAAAAAAAAAAAAAAAAAAIAAAACSFJAAAAAAAAAAAAAAAAAAAAf/Z',
    dotColor: '#b87355',
    dotBorder: false
  },
  {
    id: 14,
    name: 'Margin Portable Table Lamp',
    price: '€265',
    image: 'data:image/jpeg;base64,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',
    dotColor: '#f5f2eb',
    dotBorder: true
  }
]

function switchDemoProduct(index = 0) {
  activeDemoIndex.value = index
  currentSlide.value = 0
  selectedColorIndex.value = 0
  quantity.value = 1
}

function nextSlide() {
  currentSlide.value = (currentSlide.value + 1) % product.value.images.length
}

function prevSlide() {
  currentSlide.value =
    (currentSlide.value - 1 + product.value.images.length) % product.value.images.length
}

function selectColor(idx = 0) {
  selectedColorIndex.value = idx
  if (idx < product.value.images.length) {
    currentSlide.value = idx
  }
}

function decreaseQty() {
  if (quantity.value > 1) quantity.value--
}

function increaseQty() {
  quantity.value++
}

function handleBuy() {
  cartCount.value += quantity.value
}

function scrollToDetails() {
  const el = document.getElementById('details-section')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="product-page">
    <header class="site-header">
      <div class="logo">NEW WORKS.</div>
      <nav class="main-nav">
        <a href="#">About</a>
        <a href="#" class="active">Shop</a>
        <a href="#">Collections</a>
        <a href="#">Inspirations</a>
      </nav>
      <div class="user-actions">
        <a href="#">Login</a>
        <a href="#">Search</a>
        <a href="#">Cart ({{ cartCount }})</a>
      </div>
    </header>

    <div class="demo-switcher">
      <span>Тест адаптивности карточки:</span>
      <button
        :class="{ active: activeDemoIndex === 0 }"
        @click="switchDemoProduct(0)"
      >
        Лампа
      </button>
      <button
        :class="{ active: activeDemoIndex === 1 }"
        @click="switchDemoProduct(1)"
      >
        Стол 
      </button>
      <button
        :class="{ active: activeDemoIndex === 2 }"
        @click="switchDemoProduct(2)"
      >
        Лампа напольная 
      </button>
      <button
        :class="{ active: activeDemoIndex === 3}"
        @click="switchDemoProduct(3)"
      >
        Лампа настольная
      </button>
      <button
        :class="{ active: activeDemoIndex === 4}"
        @click="switchDemoProduct(4)"
      >
        Зеркало
      </button>
            <button
        :class="{ active: activeDemoIndex === 5 }"
        @click="switchDemoProduct(5)"
      >
        Лампа 1
      </button>
            <button
        :class="{ active: activeDemoIndex === 6 }"
        @click="switchDemoProduct(6)"
      >
        Лампа 2
      </button>
            <button
        :class="{ active: activeDemoIndex === 7 }"
        @click="switchDemoProduct(7)"
      >
        Лампа 3
      </button>
            <button
        :class="{ active: activeDemoIndex === 8 }"
        @click="switchDemoProduct(8)"
      >
        Лампа 4
      </button>    
    </div>

    <section class="product-hero">
      <div class="gallery-column">
        <div class="image-stage">
          <button class="slide-arrow left" @click="prevSlide" aria-label="Previous image">‹</button>
          <img
            :src="product.images[currentSlide]"
            :alt="product.name"
            class="hero-product-img"
          />
          <button class="slide-arrow right" @click="nextSlide" aria-label="Next image">›</button>
        </div>

        <div class="gallery-dots">
          <button
            v-for="(img, idx) in product.images"
            :key="idx"
            class="slide-dot"
            :class="{ active: currentSlide === idx }"
            @click="currentSlide = idx"
          ></button>
        </div>
      </div>

      <div class="info-column">
        <div class="info-content">
          <h1 class="product-title">{{ product.name }}</h1>
          <p class="product-designer">{{ product.designer }}</p>
          <div class="product-price">€{{ totalPrice }}</div>
          <div class="price-divider"></div>

          <p class="product-short-desc">{{ product.shortDesc }}</p>

          <div class="color-selector">
            <button
              v-for="(color, idx) in product.colors"
              :key="color.name"
              class="swatch-btn"
              :class="{ selected: selectedColorIndex === idx }"
              :style="{ backgroundColor: color.hex }"
              :title="color.name"
              @click="selectColor(idx)"
            ></button>
          </div>

          <div class="quantity-pill">
            <button class="qty-btn" @click="decreaseQty">—</button>
            <span class="qty-value">{{ quantity }}</span>
            <button class="qty-btn" @click="increaseQty">+</button>
          </div>

          <button class="buy-btn" @click="handleBuy">Buy</button>
        </div>

        <button class="details-anchor-btn" @click="scrollToDetails">
          Details →
        </button>
      </div>
    </section>

    <section id="details-section" class="details-section">
      <div class="details-container">
        <div class="description-block">
          <h2 class="details-heading">Description</h2>
          <p class="full-description-text">{{ product.fullDesc }}</p>
        </div>

        <div class="specs-block">
          <h2 class="details-heading">Specifications</h2>
          <table class="specs-table">
            <tbody>
              <tr v-for="row in product.specs" :key="row.label">
                <td class="spec-label">{{ row.label }}</td>
                <td class="spec-value">{{ row.value }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="similar-section">
      <div class="similar-header">
        <h2 class="similar-title">You may also like</h2>
      </div>

      <div class="tiles-grid">
        <ProductTile
          v-for="item in similarProducts"
          :key="item.id"
          :name="item.name"
          :price="item.price"
          :image="item.image"
          :dot-color="item.dotColor"
          :dot-border="item.dotBorder"
          @add-to-cart="cartCount++"
        />
      </div>
    </section>
  </div>
  <footer class="socials-footer">
      <div class="footer-top">
        <div class="footer-brand">
          <div class="logo">NEW WORKS.</div>
          <p class="footer-tagline">Copenhagen based design brand.</p>
        </div>

        <div class="footer-nav-columns">
          <div class="footer-col">
            <h4>Navigation</h4>
            <a href="#">Shop</a>
            <a href="#">Collections</a>
            <a href="#">About</a>
            <a href="#">Inspirations</a>
          </div>

          <div class="footer-col">
            <h4>Customer Care</h4>
            <a href="#">Contact</a>
            <a href="#">Shipping & Returns</a>
            <a href="#">FAQ</a>
            <a href="#">Terms & Conditions</a>
          </div>

          <div class="footer-col">
            <h4>Socials</h4>
            <a href="#">Instagram</a>
            <a href="#">Pinterest</a>
            <a href="#">LinkedIn</a>
            <a href="#">Facebook</a>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <span>© 2026 New Works. All rights reserved.</span>
        <span>Copenhagen, Denmark</span>
      </div>
    </footer>
</template>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background-color: #ededed;
    color: #333333;
    -webkit-font-smoothing: antialiased;
}

a {
    color: inherit;
    text-decoration: none;
}

.site-header {
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 13px;
    padding: 35px 40px;
    width: 100%;
    position: relative;
    background-color: #ededed;
}

.logo {
    position: absolute;
    left: 40px;
    font-size: 20px;
    font-weight: 700;
    letter-spacing: 1px;
    line-height: 1;
}

.main-nav {
    display: flex;
    gap: 25px;
}

.main-nav a,
.user-actions a {
    color: #888888;
    transition: color 0.2s ease;
}

.main-nav a.active,
.main-nav a:hover,
.user-actions a:hover {
color: #000000;
}
.user-actions {
position: absolute;
right: 40px;
display: flex;
gap: 25px;
}
.demo-switcher {
display: flex;
align-items: center;
gap: 10px;
padding: 8px 40px;
font-size: 11px;
color: #777777;
background-color: #e4e4e4;
}
.demo-switcher button {
background: #ffffff;
border: 1px solid #cccccc;
padding: 4px 10px;
border-radius: 12px;
font-size: 11px;
cursor: pointer;
}
.demo-switcher button.active {
background: #3b3b3b;
color: #ffffff;
border-color: #3b3b3b;
}
.product-hero {
display: flex;
min-height: calc(100vh - 90px);
padding: 20px 40px 40px 40px;
background-color: #ededed;
}
.gallery-column {
flex: 1.15;
display: flex;
flex-direction: column;
justify-content: center;
align-items: center;
position: relative;
padding: 20px;
}
.image-stage {
width: 100%;
max-width: 480px;
aspect-ratio: 1 / 1;
display: flex;
align-items: center;
justify-content: center;
position: relative;
}
.hero-product-img {
width: 78%;
height: 78%;
object-fit: contain;
transition: opacity 0.25s ease, transform 0.3s ease;
}
.slide-arrow {
position: absolute;
top: 50%;
transform: translateY(-50%);
background: none;
border: none;
font-size: 28px;
color: #999999;
cursor: pointer;
padding: 10px;
transition: color 0.2s ease;
}
.slide-arrow:hover {
color: #000000;
}
.slide-arrow.left {
left: 0;
}
.slide-arrow.right {
right: 0;
}
.gallery-dots {
display: flex;
gap: 10px;
margin-top: 20px;
}
.slide-dot {
width: 7px;
height: 7px;
border-radius: 50%;
border: none;
background-color: #c4c4c4;
cursor: pointer;
transition: background-color 0.2s ease, transform 0.2s ease;
}
.slide-dot.active {
background-color: #3b3b3b;
transform: scale(1.25);
}
.info-column {
flex: 1;
display: flex;
flex-direction: column;
justify-content: center;
position: relative;
padding: 40px 40px 40px 60px;
}
.info-content {
max-width: 520px;
width: 100%;
}
.product-title {
font-size: 22px;
font-weight: 400;
color: #2b2b2b;
margin-bottom: 12px;
}
.product-designer {
font-size: 12px;
color: #888888;
margin-bottom: 34px;
}
.product-price {
font-size: 16px;
color: #2b2b2b;
margin-bottom: 24px;
}
.price-divider {
width: 260px;
height: 1px;
background-color: #d8d8d8;
margin-bottom: 28px;
}
.product-short-desc {
font-size: 12px;
line-height: 1.75;
color: #777777;
margin-bottom: 36px;
}
.color-selector {
display: flex;
gap: 14px;
margin-bottom: 28px;
}
.swatch-btn {
width: 18px;
height: 18px;
border-radius: 50%;
border: none;
cursor: pointer;
transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.swatch-btn.selected {
box-shadow: 0 0 0 2px #ededed, 0 0 0 3.5px #3b3b3b;
}
.quantity-pill {
display: flex;
align-items: center;
justify-content: space-between;
width: 100%;
height: 44px;
border: 1px solid #999999;
border-radius: 999px;
padding: 0 24px;
margin-bottom: 16px;
}
.qty-btn {
background: none;
border: none;
font-size: 15px;
color: #555555;
cursor: pointer;
padding: 4px 8px;
}
.qty-btn:hover {
color: #000000;
}
.qty-value {
font-size: 13px;
color: #2b2b2b;
}
.buy-btn {
width: 100%;
height: 46px;
background-color: #3b3b3b;
color: #ffffff;
border: none;
border-radius: 999px;
font-size: 13px;
cursor: pointer;
transition: background-color 0.2s ease;
}
.buy-btn:hover {
background-color: #222222;
}
.details-anchor-btn {
position: absolute;
bottom: 10px;
right: 20px;
background: none;
border: none;
font-size: 12px;
color: #555555;
cursor: pointer;
transition: color 0.2s ease;
}
.details-anchor-btn:hover {
color: #000000;
}
.details-section {
background-color: #ffffff;
padding: 90px 40px;
border-top: 1px solid #e0e0e0;
}
.details-container {
max-width: 1120px;
margin: 0 auto;
display: grid;
grid-template-columns: 1fr 1.2fr;
gap: 80px;
}
.details-heading {
font-size: 20px;
font-weight: 400;
color: #2b2b2b;
margin-bottom: 24px;
}
.full-description-text {
font-size: 13px;
line-height: 1.8;
color: #666666;
}
.specs-table {
width: 100%;
border-collapse: collapse;
}
.specs-table tr {
border-bottom: 1px solid #e6e6e6;
}
.specs-table tr:first-child {
border-top: 1px solid #e6e6e6;
}
.spec-label {
padding: 14px 12px 14px 0;
font-size: 12px;
color: #888888;
width: 42%;
}
.spec-value {
padding: 14px 0;
font-size: 12px;
color: #2b2b2b;
}
.similar-section {
background-color: #ffffff;
padding: 20px 40px 80px 40px;
}
.similar-header {
margin-bottom: 25px;
}
.similar-title {
font-size: 22px;
font-weight: 400;
color: #2b2b2b;
}
.tiles-grid {
display: grid;
grid-template-columns: repeat(4, 1fr);
border-top: 1px solid #dbdbdb;
border-left: 1px solid #dbdbdb;
}
.product-tile {
border-right: 1px solid #dbdbdb;
border-bottom: 1px solid #dbdbdb;
aspect-ratio: 1 / 1.1;
position: relative;
display: flex;
flex-direction: column;
background-color: #ededed;
overflow: hidden;
}
.add-btn {
position: absolute;
top: 20px;
right: 20px;
background: none;
border: none;
font-size: 16px;
color: #999999;
cursor: pointer;
z-index: 2;
}
.tile-image-wrapper {
width: 100%;
height: 100%;
position: absolute;
top: 0;
left: 0;
z-index: 0;
}
.tile-img {
position: absolute;
top: 60px;
left: 90px;
width: 60%;
height: 60%;
transition: transform 0.3s ease;
}
.product-tile:hover .tile-img {
transform: scale(1.08);
}
.tile-info {
position: relative;
z-index: 1;
margin-top: auto;
padding: 20px;
text-align: center;
display: flex;
flex-direction: column;
align-items: center;
background: linear-gradient(to top, rgba(237, 237, 237, 0.9) 70%, rgba(237, 237, 237, 0));
}
.tile-name {
font-size: 12px;
font-weight: 400;
color: #333333;
margin-bottom: 10px;
}
.color-dot {
width: 8px;
height: 8px;
border-radius: 50%;
margin-bottom: 10px;
}
.tile-price {
font-size: 11px;
color: #777777;
}
@media (max-width: 1024px) {
.product-hero {
flex-direction: column;
}
.info-column {
padding: 30px 0 50px 0;
}
.details-container {
grid-template-columns: 1fr;
gap: 40px;
}
.tiles-grid {
grid-template-columns: repeat(2, 1fr);
}
}
@media (max-width: 768px) {

.site-header {
flex-direction: column;
gap: 15px;
}
.logo,
.user-actions {
position: static;
}
.tiles-grid {
grid-template-columns: 1fr;
}
}
.socials-footer {
background-color: #ededed;
padding: 70px 40px 40px 40px;
border-top: 1px solid #dbdbdb;
}
.footer-top {
display: flex;
justify-content: space-between;
margin-bottom: 60px;
}
.footer-brand .logo {
position: static;
margin-bottom: 12px;
}
.footer-tagline {
font-size: 12px;
color: #777777;
}
.footer-nav-columns {
display: flex;
gap: 80px;
}
.footer-col {
display: flex;
flex-direction: column;
gap: 10px;
}
.footer-col h4 {
font-size: 12px;
font-weight: 600;
color: #000000;
margin-bottom: 6px;
}
.footer-col a {
font-size: 12px;
color: #777777;
transition: color 0.2s ease;
}
.footer-col a:hover {
color: #000000;
}
.footer-bottom {
display: flex;
justify-content: space-between;
font-size: 11px;
color: #888888;
padding-top: 25px;
border-top: 1px solid #dbdbdb;
}
@media (max-width: 1024px) {
.tiles-grid {
grid-template-columns: repeat(2, 1fr);
}
}
</style>
}
</style>
