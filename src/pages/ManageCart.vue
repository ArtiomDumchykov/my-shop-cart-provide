<template>
    <div>
        <h2>ManageCart - Кошик</h2>
        <p v-if="cartItems?.length === 0">Cart is empty</p>
        <p v-if="cartItems?.length === 0">Кошик порожній</p>
        
        <p v-if="cartItems?.length !== 0">totalPrice: {{ totalPrice }}</p>
        
        <ul 
            v-if="cartItems?.length !== 0"
            class="cart__list"
        >
            <li 
                class="item__cart"
                v-for="(item, index) in cartItems" :key="index"
                
            >
                <img 
                    :src="item.image" 
                    :alt="item.name" 
                    width="50"
                    class="cart__img _img"
                >
                <p>{{ item.name }} - {{ item.price }} грн</p>

                <button 
                    class="buy-button"
                    v-on:click="removeItem(index)"
                >
                    Видалити
                </button>
                    
                
            </li>
        </ul>



        <h3>Cart Items 2</h3>
        <p v-if="cartItems2?.length !== 0">totalPrice: {{ totalPrice2 }}</p>
        <ul 
            v-if="cartItems2?.length !== 0"
            class="cart__list"
        >
            <li 
                class="item__cart"
                v-for="(item, index) in cartItems2" :key="index"
                
            >
                <img 
                    :src="item.product.image" 
                    :alt="item.product.name" 
                    width="50"
                    class="cart__img _img"
                >
                <p>{{ item.product.name }} - {{ item.product.price }} грн</p>


                <p>Count product: {{ item.count }}</p>

                <button 
                    class="buy-button"
                    v-on:click="increment(item.product)"
                >
                    increment
                </button>
                <button 
                    class="buy-button"
                    v-on:click="removeItem(index)"
                >
                    Видалити
                </button>
                    
                
            </li>
        </ul>
        
    </div>
</template>


<script>
import { inject } from 'vue';

    export default {
        name: "ManageCart",
        // data() {
        //     return ({
        //         cartItems: []
        //     })
        // },
        // props: {
        //     cartItems: {
        //         type: Array,
        //         required: true
        //     },
        //     totalPrice: {
        //         type: Number
        //     }
        // },
        // methods: {
        //     onRemoveToCart(index) {
        //         console.log(index)
        //     }
        // }
        setup() {
            const cartItems = inject("cartItems");
            const cartItems2 = inject("cartItems2");
            const totalPrice = inject("totalPrice");
            const totalPrice2 = inject("totalPrice2");
            const removeItem = inject("removeItem");
            const increment = inject("increment");


            // function onRemoveToCart(index) {
            //     removeItem(index)
            // }

            return {
                cartItems,
                cartItems2,
                totalPrice,
                totalPrice2,

                // removeItem: onRemoveToCart
                removeItem,
                increment
            }
        }
    }
</script>



<style scoped>

</style> 