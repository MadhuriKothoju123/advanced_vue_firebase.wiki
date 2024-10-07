# mapState:
![image](https://github.com/user-attachments/assets/03e37f1e-2368-4b0c-90c9-e6de5b618de1)

# difference between getState and mapWritableState:
mapState: This is used to map read-only state from your Pinia store into your component. When you use mapState, the state properties are accessible in your component, but you can't modify them directly since they are treated as read-only.

mapWritableState: This allows you to map writable state from your store into your component. Unlike mapState, it enables you to modify the state directly from your component.

