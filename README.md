// 1. Setup the 3D World (Scene, Camera, Renderer)
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// 2. The M416 "Object" 
// In a real project, you'd use a GLTFLoader to bring in a .gltf file of the M416
const loader = new THREE.GLTFLoader();
loader.load('path/to/m416_model.gltf', function (gltf) {
    const m416 = gltf.scene;
    scene.add(m416);
    
    // Position it in the "First Person" view
    m416.position.set(0.5, -0.5, -1); 
});

// 3. Shooting Logic (Raycasting)
const raycaster = new THREE.Raycaster();
const mouse = new THREE.Vector2(0, 0); // Center of screen (crosshair)

function fireWeapon() {
    // Update the ray from the camera through the center of the screen
    raycaster.setFromCamera(mouse, camera);
    
    // Check if we hit an object
    const intersects = raycaster.intersectObjects(scene.children);
    if (intersects.length > 0) {
        console.log("Hit registered at: ", intersects[0].point);
        // Add muzzle flash or impact effect code here
    }
}

// 4. Recoil Animation Logic
function applyRecoil(weapon) {
    weapon.rotation.x -= 0.1; // Kick up
    setTimeout(() => { weapon.rotation.x += 0.1; }, 50); // Return
}

// Listen for the "Shoot" click
window.addEventListener('mousedown', () => {
    fireWeapon();
});

