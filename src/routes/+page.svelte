<script>
    import bgTop from "../assets/images/bg-pattern-top.svg";
    import bgBottom from "../assets/images/bg-pattern-bottom.svg";
    import bgCard from "../assets/images/bg-pattern-card.svg";
    import avatar from "../assets/images/image-victor.jpg";
</script>

<main
    class="w-screen h-screen relative bg-blue-600 flex items-center justify-center overflow-hidden"
>
    <img
        src={bgTop}
        alt=""
        class="absolute top-0 left-0 -translate-x-36 -translate-y-36 md:-translate-x-96 md:-translate-y-96 sm:w-[50rem]"
    />
    <img
        src={bgBottom}
        alt=""
        class="absolute bottom-0 right-0 translate-x-36 translate-y-36 md:translate-x-96 md:translate-y-96 sm:w-[50rem]"
    />
    <div
        class="container w-[90%] max-w-[400px] rounded-2xl bg-white flex flex-col items-center z-1 space-y-4 mx-auto"
    >
        <img src={bgCard} alt="" class="w-full rounded-t-2xl" />
        <img src={avatar} alt="" class="rounded-full -mt-16" />
        <div class="text-center w-full">
            <p class="font-semibold">
                Victor Crest <span class="text-grey-500 font-normal">26</span>
            </p>
            <p class="text-grey-500">London</p>
        </div>
        <div
            class="border-t border-grey-500 w-full px-10 py-5 mt-4 grid grid-cols-3 text-center bottomRow"
        >
            <p>
                80K <span class="block">Followers</span>
            </p>
            <p>803K <span class="block">Likes</span></p>
            <p>1.4K <span class="block">Photos</span></p>
        </div>
    </div>
</main>
