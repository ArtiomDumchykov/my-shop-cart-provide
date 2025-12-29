<template>
    <div>
        <h2>Пошук товару</h2>
        <input type="text" v-model="searchQuery" placeholder="Введіть назву твоару">
        <p>{{ searchQuery }}</p>
        <!-- <ProductList :products="products"/> -->

        <ManageCart/>

        <p v-if="filteredProducts.length === 0">No search</p>
        <ProductList v-else :products="filteredProducts" />
    </div>
</template>

<script>
import { computed, provide, ref } from 'vue';

import ProductList from '../components/ProductList.vue';
import ManageCart from './ManageCart.vue';

export default {
    // data() {
    //     return {
    //         cartItems: [],
    //         searchQuery: "",
    //         products: [
    //                 {
    //                     name: "Смартфон Samsung Galaxy S23",
    //                     price: 777,
    //                     image: "https://img.freepik.com/free-photo/white-cell-phone-box-background_58702-4721.jpg"
    //                 },
    //                 {
    //                     name: "Ноутбук Apple MacBook Air M2",
    //                     price: 58000,
    //                     image: "https://img.freepik.com/free-photo/workplace-with-laptop-stand-near-eyeglasses_23-2148040478.jpg"
    //                 },
    //                 {
    //                     name: "Бездротові навушники Sony",
    //                     price: 7800,
    //                     image: "https://img.freepik.com/free-photo/closeup-shot-white-wireless-headphones-with-their-case-white-background_181624-31412.jpg"
    //                 },
    //                 {
    //                     name: "Механічна клавіатура HyperX",
    //                     price: 4500,
    //                     image: "https://img.freepik.com/free-photo/top-view-keyboard-mouse-arrangement_23-2149386333.jpg"
    //                 },
    //                 {
    //                     name: "Смарт-годинник Apple Watch Series 9",
    //                     price: 17000,
    //                     image: "https://img.freepik.com/free-photo/modern-sport-adult-hand-lifestyle_1127-2745.jpg"
    //                 },
    //                 {
    //                     name: "Портативна колонка JBL Series 1",
    //                     price: 5200,
    //                     image: "https://img.freepik.com/free-photo/still-life-tech-device_23-2150722602.jpg"
    //                 },
    //                 {
    //                     name: "Телевізор Samsung 4K QLED",
    //                     price: 28000,
    //                     image: "https://img.freepik.com/free-photo/landscape-nature-scene-tv-appliance-generative-ai_188544-12122.jpg"
    //                 },
    //                 {
    //                     name: "Фітнес-браслет Xiaomi Mi Band 7",
    //                     price: 1800,
    //                     image: "https://img.freepik.com/free-photo/futuristic-virtual-reality-headset-illuminates-dark-studio-shot-generated-by-ai_188544-13298.jpg"
    //                 }
    //         ],
    //     };
    // },
    // computed: {
    //     filteredProducts: function () {
    //         // Фільтруємо список товарів на основі тексту пошуку
    //         return this.products.filter(function (product) {
    //             return product.name.toLowerCase().includes(this.searchQuery.trim().toLowerCase());
    //         }.bind(this));
    //     },

    //     // filteredProducts: function() {
    //     //     const searchQuery = this.searchQuery;

    //     //     console.log("[INFO] - this filteredProducts", this)
    //     //     return this.products.filter(function(product) {
    //     //         console.log("[INFO] - this filter", this)
    //     //         return product.name.toLowerCase().includes(searchQuery.toLowerCase())
    //     //     })
    //     // },
    //     filteredProducts2: function() {
    //         console.log("[INFO] - this filteredProducts", this)
    //         return this.products.filter((product) => {
    //             console.log("[INFO] - this filter", this)
    //             return product.name === this.searchQuery
    //         })
    //     },
    //     totalPrice() {
    //         return this.cartItems.reduce((acc, item) => acc + item.price, 0)
    //     }
    // },
    // methods: {
    //     addToCart(data) {
    //         // alert("PRODUCT-CARD",JSON.stringify(data))

    //         // const product = this.cartItems.find((item) => item.name === data.name);

    //         // if (product) {
    //         //     alert("Product addded to cart");
    //         //     return
    //         // }

    //         this.cartItems.push(data)
    //     },
    //     removeToCart(index) {
    //         this.cartItems = this.cartItems.filter((item, itemIndex) => itemIndex !== index)
    //         // this.cartItems.splice(index, 1)
    //     }
    // },


    setup() {

        const cartItems2 = ref([
            // {   
            //     count: 1,
            //     product: {
            //         name: "Mac",
            //         price: 777,
            //         image: "https://mysite.com/mac.img"
            //     }
            // }
        ])



        const searchQuery = ref("");
        const cartItems = ref([]);
        const products = ref([
            {
                name: "Смартфон Samsung Galaxy S23",
                price: 777,
                image: "https://img.freepik.com/free-photo/white-cell-phone-box-background_58702-4721.jpg"
            },
            {
                name: "Ноутбук Apple MacBook Air M2",
                price: 58000,
                image: "https://img.freepik.com/free-photo/workplace-with-laptop-stand-near-eyeglasses_23-2148040478.jpg"
            },
            {
                name: "Бездротові навушники Sony",
                price: 7800,
                image: "https://img.freepik.com/free-photo/closeup-shot-white-wireless-headphones-with-their-case-white-background_181624-31412.jpg"
            },
            {
                name: "Механічна клавіатура HyperX",
                price: 4500,
                image: "https://img.freepik.com/free-photo/top-view-keyboard-mouse-arrangement_23-2149386333.jpg"
            },
            {
                name: "Смарт-годинник Apple Watch Series 9",
                price: 17000,
                image: "https://img.freepik.com/free-photo/modern-sport-adult-hand-lifestyle_1127-2745.jpg"
            },
            {
                name: "Портативна колонка JBL Series 1",
                price: 5200,
                image: "https://img.freepik.com/free-photo/still-life-tech-device_23-2150722602.jpg"
            },
            {
                name: "Телевізор Samsung 4K QLED",
                price: 28000,
                image: "https://img.freepik.com/free-photo/landscape-nature-scene-tv-appliance-generative-ai_188544-12122.jpg"
            },
            {
                name: "Фітнес-браслет Xiaomi Mi Band 7",
                price: 1800,
                image: "https://img.freepik.com/free-photo/futuristic-virtual-reality-headset-illuminates-dark-studio-shot-generated-by-ai_188544-13298.jpg"
            }
        ])


        const filteredProducts = computed(function () {
            // Фільтруємо список товарів на основі тексту пошуку
            return products.value.filter(function (product) {
                return product.name.toLowerCase().includes(searchQuery.value.trim().toLowerCase());
            });
        })

        const totalPrice = computed(function () {
            return cartItems.value.reduce((acc, item) => acc + item.price, 0)
        })

        const totalPrice2 = computed(function () {
            return cartItems2.value.reduce((acc, item) => acc + (item.product.price * item.count), 0)
        })
        

        function addToCard(product) {
            console.log("[INFO] - product", product)

            const isProduct = cartItems.value.find(item => item.name.toLowerCase() === product.name.toLowerCase())

            if (isProduct) {
                return
            }

            cartItems.value.push(product)

            cartItems2.value.push({
                count: 1,
                product
            })
        }

        function removeItem(index) {
            cartItems.value.splice(index, 1)
        }


        function increment(product) {
            console.log("[INFO - increment product]", product)
            console.log("[INFO - increment cartItems2.value]", cartItems2.value)

            const _product = cartItems2.value.find((item) => item.product.name.toLowerCase() === product.name.toLowerCase())

            if (!_product) {
                return
            }

            _product.count += 1;
            // _product.count++;
        }

        provide("cartItems", cartItems);
        provide("cartItems2", cartItems2);
        provide("totalPrice", totalPrice);
        provide("totalPrice2", totalPrice2);

        provide("addToCard", addToCard);
        provide("removeItem", removeItem);

        provide("increment", increment);

        return {
            searchQuery,
            products,
            filteredProducts,
        }

    },
    components: {
        ProductList,
        ManageCart
    },
};
</script>

<style scoped>
input {
    width: 100%;
    /* Займає всю ширину контейнера */
    max-width: 600px;
    /* Обмеження ширини */
    margin: 0 auto 20px;
    /* Центрування і відступ знизу */
    padding: 10px 15px;
    /* Відступи всередині інпуту */
    font-size: 16px;
    /* Розмір тексту */
    border: 1px solid #ccc;
    /* Світло-сіра рамка */
    border-radius: 25px;
    /* Закруглені кути */
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    /* Легка тінь */
    transition: all 0.3s ease;
    /* Анімація змін кольору */
}

input:focus {
    outline: none;
    /* Забирає стандартну синю рамку браузера */
    border: 1px solid #007bff;
    /* Синя рамка */
    box-shadow: 0 3px 8px rgba(0, 123, 255, 0.4);
    /* Яскравіша тінь */
}

h2 {
    text-align: center;
    /* Текст по центру */
    margin-bottom: 20px;
    /* Відступ знизу */
}
</style>
