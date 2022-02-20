
<template>
	<view class="content">
		<image class="logo" src="/static/logo.png"></image>
		<view class="text-area">
			<text class="title">{{title}}</text>
		</view>
		<button type="default" @click="gettoken">gettoken</button>

		<button type="default" @click="scan">所得到的</button>
	</view>
</template>

<script>
	import {
		getToken,
		getIdCard
	} from '@/commom/api.js'
	export default {
		data() {
			return {
				title: 'Hello',
				access_token: '',
				image: ''
			}
		},
		onLoad() {
			// this.gettoken()
		},
		methods: {
			gettoken() {
				getToken().then(res => {
					console.log("-=getToken==dd==", res);
					this.access_token = res.access_token
					//this.getidCard()
					uni.showToast({
						 title:res.access_token
					})
				});
			},


			//-front：身份证含照片的一面 -back：身份证带国徽的一面
			getidCard(image) {
				let params = {
					access_token: this.access_token,
					data:{
						id_card_side: 'back',
							image: image,
					}
				}
				console.log("-=身份证====", params);
				getIdCard(params).then(res => {
					console.log("-=身份证====", res);
					
					uni.showModal({
						content:res
					})
				})
			},
			scan() {
				var me = this;
				uni.chooseImage({
					count: 1,
					sizeType: ['compressed'],
					sourceType: ['album', 'camera'],
					success: function(res) {
						var tempFilePath = res.tempFilePaths[0];
						me.tempFile = tempFilePath;
						plus.io.resolveLocalFileSystemURL(me.tempFile, function(entry) {
							entry.file(function(file) {
								var fileReader = new plus.io.FileReader();
								fileReader.readAsDataURL(file);
								fileReader.onloadend = function(evt) {
									console.log("==" + evt.target.result);
									
									// that. = evt.target.result.split(",")[1];
									// that.src=evt.target.result;
									uni.showToast({
										title: evt.target.result.split(",")[1]
									})
									me.getidCard(evt.target.result.split(",")[1])
								}
							})
						})

					}

				})


			},



		}
	}
</script>

<style>
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	.logo {
		height: 200rpx;
		width: 200rpx;
		margin-top: 200rpx;
		margin-left: auto;
		margin-right: auto;
		margin-bottom: 50rpx;
	}

	.text-area {
		display: flex;
		justify-content: center;
	}

	.title {
		font-size: 36rpx;
		color: #8f8f94;
	}
</style>
