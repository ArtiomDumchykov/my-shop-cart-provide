<template>
    <div class="product-card">
        <img 
            :src="image" 
            :alt="name" 
            class="product-image" 
        />
        <h2>{{ name }}</h2>
        <p>{{ description }}</p>
        <p class="price">{{ price }} грн</p>
        <button 
            class="buy-button"
            v-on:click="addToCard"
        >
            Купити
        </button>
    </div>
</template>

<script>
import { inject } from 'vue';

export default {
    props: {
        name: String,
        description: String,
        price: Number,
        image: String
    },
    // methods: {
    //     onAddToCart() {

    //         const addToCard =  inject("addToCard");

    //         const data = {
    //             name:  this.name,
    //             price: this.price,
    //             image: this.image,
    //         }

    //         addToCard(data)

    //         return 
    //     }
    // },
    setup(props) {
        const addToCard =  inject("addToCard");

        function onAddToCart() {
            const data = {
                name:  props.name,
                price: props.price,
                image: props.image,
            }

            addToCard(data)
        }

        return {
            addToCard: onAddToCart
        }

    }
};
</script>

<style scoped>
.product-card {
    max-width: 300px;
    border: 1px solid #e0e0e0;
    border-radius: 12px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    text-align: center;
}

.product-image {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.price {
    font-size: 18px;
    font-weight: bold;
    color: #28a745;
}

.buy-button {
    background: #007bff;
    color: #fff;
    font-weight: bold;
    border: none;
    border-radius: 6px;
    padding: 10px 20px;
    cursor: pointer;
    margin-bottom: 20px;
}

.buy-button:hover {
    background: #0056b3;
}
</style>