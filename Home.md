Welcome to the pink-glowh wiki!

import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

export default function LandingPage() {
  return (
    <div
      className="min-h-screen flex flex-col font-serif bg-pink-50"
      style={{
        backgroundImage:
          "url('https://www.toptal.com/designers/subtlepatterns/uploads/pink_rice.png')",
        backgroundRepeat: "repeat",
      }}
    >
      {/* Header */}
      <header className="bg-pink-500/90 text-white text-center py-12 shadow-lg">
        <motion.h1
          initial={{ opacity: 0, y: -30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8 }}
          className="text-5xl font-extrabold tracking-wide italic"
          style={{ fontFamily: "'Playfair Display', serif" }}
        >
          Pink Glow
        </motion.h1>
        <p className="mt-2 text-xl italic" style={{ fontFamily: "'Dancing Script', cursive" }}>
          Revela la luz que llevas dentro
        </p>
        <Button className="mt-6 bg-white text-pink-600 font-bold hover:bg-gray-200 rounded-full px-6 py-3">
          Comprar ahora
        </Button>
      </header>

      {/* Descripción del Producto */}
      <section className="py-16 px-6 text-center max-w-3xl mx-auto">
        <h2 className="text-3xl font-semibold mb-4 text-pink-700" style={{ fontFamily: "'Playfair Display', serif" }}>
          Suero Facial Revitalizante
        </h2>
        <p className="text-lg leading-relaxed text-gray-700" style={{ fontFamily: "'Nunito', sans-serif" }}>
          Pink Glow es un suero facial de alta gama diseñado para revitalizar,
          iluminar y rejuvenecer la piel. Su ingrediente principal es un extracto
          purificado de esperma de salmón, rico en ADN y PDRN, que estimula la
          regeneración de los tejidos, mejora la elasticidad y restaura la barrera
          cutánea.
        </p>
      </section>

      {/* Ingredientes Clave */}
      <section className="py-16 bg-pink-100/60 px-6 rounded-2xl">
        <h2 className="text-3xl font-semibold text-center mb-10 text-pink-700" style={{ fontFamily: "'Playfair Display', serif" }}>
          Ingredientes Clave
        </h2>
        <div className="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          {[
            {
              title: "Extracto de Esperma de Salmón",
              desc: "Rico en ADN y PDRN que reparan el daño celular y promueven colágeno y elastina.",
            },
            {
              title: "Ácido Hialurónico de Triple Peso",
              desc: "Hidratación profunda en todas las capas de la piel.",
            },
            {
              title: "Niacinamida (Vitamina B3)",
              desc: "Mejora la textura, unifica el tono y reduce el enrojecimiento.",
            },
            {
              title: "Extracto de Algas Marinas",
              desc: "Protege de la contaminación y aporta antioxidantes.",
            },
            {
              title: "Vitamina E",
              desc: "Antioxidante potente que protege contra radicales libres.",
            },
          ].map((item, i) => (
            <motion.div
              key={i}
              initial={{ opacity: 0, y: 30 }}
              whileInView={{ opacity: 1, y: 0 }}
              transition={{ duration: 0.6, delay: i * 0.2 }}
              viewport={{ once: true }}
            >
              <Card className="shadow-lg rounded-2xl h-full border-pink-200 border bg-white/80">
                <CardContent className="p-6 text-center">
                  <h3 className="text-xl font-semibold mb-2 text-pink-600" style={{ fontFamily: "'Playfair Display', serif" }}>
                    {item.title}
                  </h3>
                  <p className="text-gray-700 text-base" style={{ fontFamily: "'Nunito', sans-serif" }}>{item.desc}</p>
                </CardContent>
              </Card>
            </motion.div>
          ))}
        </div>
      </section>

      {/* Beneficios */}
      <section className="py-16 px-6 text-center max-w-4xl mx-auto">
        <h2 className="text-3xl font-semibold mb-6 text-pink-700" style={{ fontFamily: "'Playfair Display', serif" }}>Beneficios</h2>
        <ul className="text-left space-y-3 list-disc list-inside text-gray-700 text-lg" style={{ fontFamily: "'Nunito', sans-serif" }}>
          <li>Rejuvenecimiento profundo: reduce líneas finas y arrugas.</li>
          <li>Luminosidad inmediata: un cutis brillante y uniforme.</li>
          <li>Hidratación duradera: piel suave, flexible y nutrida.</li>
          <li>Mejora de la firmeza: aumenta la elasticidad de la piel.</li>
          <li>Reparación y protección contra agresores externos.</li>
        </ul>
      </section>

      {/* Testimonios */}
      <section className="py-16 bg-pink-100/60 px-6 rounded-2xl">
        <h2 className="text-3xl font-semibold text-center mb-10 text-pink-700" style={{ fontFamily: "'Playfair Display', serif" }}>Testimonios</h2>
        <div className="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          {[
            {
              name: "María G.",
              feedback: "Desde que uso Pink Glow, mi piel se ve más luminosa y joven. ¡Lo recomiendo totalmente!",
            },
            {
              name: "Laura P.",
              feedback: "Me encanta la textura y cómo deja mi piel hidratada durante todo el día.",
            },
            {
              name: "Claudia R.",
              feedback: "He probado muchos sueros, pero este es único. Mis líneas finas han disminuido notablemente.",
            },
          ].map((testimonial, i) => (
            <motion.div
              key={i}
              initial={{ opacity: 0, y: 30 }}
              whileInView={{ opacity: 1, y: 0 }}
              transition={{ duration: 0.6, delay: i * 0.2 }}
              viewport={{ once: true }}
            >
              <Card className="shadow-lg rounded-2xl h-full border border-pink-200 bg-white/80">
                <CardContent className="p-6 text-center">
                  <p className="italic text-gray-700 mb-4 text-lg" style={{ fontFamily: "'Nunito', sans-serif" }}>“{testimonial.feedback}”</p>
                  <h3 className="text-lg font-semibold text-pink-600" style={{ fontFamily: "'Playfair Display', serif" }}>{testimonial.name}</h3>
                </CardContent>
              </Card>
            </motion.div>
          ))}
        </div>
      </section>

      {/* Modo de Uso */}
      <section className="py-16 px-6 text-center max-w-3xl mx-auto">
        <h2 className="text-3xl font-semibold mb-4 text-pink-700" style={{ fontFamily: "'Playfair Display', serif" }}>Modo de Uso</h2>
        <p className="text-gray-700 text-lg leading-relaxed" style={{ fontFamily: "'Nunito', sans-serif" }}>
          Aplica unas gotas de Pink Glow sobre rostro y cuello limpios, por la
          mañana y noche, antes de la crema hidratante. Masajea suavemente hasta
          su completa absorción.
        </p>
      </section>

      {/* CTA */}
      <section className="py-20 text-center bg-pink-500/90 text-white rounded-2xl shadow-lg">
        <h2 className="text-3xl font-semibold mb-4" style={{ fontFamily: "'Playfair Display', serif" }}>Pink Glow</h2>
        <p className="mb-6 italic text-lg" style={{ fontFamily: "'Dancing Script', cursive" }}>Revela la luz que llevas dentro</p>
        <Button className="bg-white text-pink-600 font-bold hover:bg-gray-200 rounded-full px-6 py-3">
          Comprar ahora
        </Button>
      </section>

      {/* Footer */}
      <footer className="bg-gray-900 text-gray-400 text-center py-6 mt-10" style={{ fontFamily: "'Nunito', sans-serif" }}>
        <p>&copy; 2025 Pink Glow - Todos los derechos reservados</p>
      </footer>
    </div>
  );
}
