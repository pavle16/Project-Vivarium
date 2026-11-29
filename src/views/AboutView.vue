<template>
    <div class="my-4">
        <!-- baner i tekst u  njemu -->
        <section class="about-hero rounded-4 p-4 p-md-5 mb-4 text-white">
            <h1 class="display-5 fw-bold mb-3">O Vivarijumu</h1>
            <p class="fs-5 mb-0 col-md-8 col-lg-5">
                Vivarium je digitalna prodavnica biljaka. Na jednom mestu možete pronaći sobne i baštenske biljke,
                povrće, voće, začinsko bilje, sukulente i drveće, uz uputstva za sadnju i negu za svaku biljku.
            </p>
        </section>
        <p class="text-body-secondary mb-5 col-lg-9">
            Biljke se ne kupuju odmah, već se rezervišu. Tako znate da će biljka biti sačuvana za vas, a mi
            vas obaveštavamo kada pristigne.
        </p>

        <div class="row g-4 mb-4">
            <!-- o projektu -->
            <section class="col-lg-6">
                <h2 class="h4 mb-3">O projektu</h2>
                <div class="card h-100">
                    <div class="card-body">
                        <p class="small text-body-secondary mb-3">
                            Vivarium je univerzitetski projekat, interaktivni prototip korisničkog interfejsa.
                        </p>
                        <ul class="list-unstyled mb-0">
                            <li class="mb-2"><i class="fa-solid fa-user text-primary me-2"></i>Autor: Pavle Vujačić</li>
                            <li class="mb-2"><i class="fa-solid fa-graduation-cap text-primary me-2"></i>Predmet: Programiranje i dizajn korisničkih interfejsa</li>
                            <li><i class="fa-solid fa-calendar text-primary me-2"></i>Godina: 2026.</li>
                        </ul>
                    </div>
                </div>
            </section>

            <!-- kontakt -->
            <section class="col-lg-6">
                <h2 class="h4 mb-3">Kontakt</h2>
                <div class="card h-100">
                    <ul class="list-unstyled card-body mb-0">
                        <li class="mb-2"><i class="fa-solid fa-location-dot text-primary me-2"></i>Cvetna 1, 11000 Beograd</li>
                        <li class="mb-2"><i class="fa-solid fa-phone text-primary me-2"></i>011 123 4567</li>
                        <li class="mb-2"><i class="fa-solid fa-envelope text-primary me-2"></i>vivarium@primer.rs</li>
                        <li><i class="fa-solid fa-clock text-primary me-2"></i>Pon–Sub, 8–20h</li>
                    </ul>
                </div>
            </section>
        </div>
    </div>
</template>

<style scoped>
/* baner */
.about-hero {
    background-color: #3a5a40;
    background-image: url('@/assets/about-banner.svg');
    background-size: cover;
    background-position: right bottom;
}

/* baner na telefonima */
@media (max-width: 767.98px) {
    .about-hero {
        background-image: linear-gradient(rgba(0, 0, 0, .5), rgba(0, 0, 0, .5)), url('@/assets/about-banner.svg');
    }
}
</style>
