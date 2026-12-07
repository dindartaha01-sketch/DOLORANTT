
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb);

const camera = new THREE.PerspectiveCamera(
    75, window.innerWidth / window.innerHeight, 0.1, 1000
);

camera.position.set(0, 1.7, 5);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
document.getElementById('game').appendChild(renderer.domElement);

const light = new THREE.HemisphereLight(0xffffff, 0x777788, 2);
scene.add(light);

const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(100, 100),
    new THREE.MeshStandardMaterial({ color: 0x55bb66 })
);
ground.rotation.x = -Math.PI / 2;
ground.position.y = 0;
scene.add(ground);

const targets = [];

function createTarget(x, z, color) {
    const geometry = new THREE.BoxGeometry(1, 1.5, 0.3);
    const material = new THREE.MeshStandardMaterial({ color });
    const target = new THREE.Mesh(geometry, material);

    target.position.set(x, 1, z);
    scene.add(target);
    targets.push(target);
}

createTarget(-4, -10, 0xff3333);
createTarget(0, -12, 0xffff33);
createTarget(4, -10, 0x3333ff);
createTarget(-2, -18, 0xff33ff);
createTarget(3, -20, 0xff8833);

const weapon = new THREE.Mesh(
    new THREE.BoxGeometry(0.25, 0.2, 0.8),
    new THREE.MeshStandardMaterial({ color: 0x333344 })
);
weapon.position.set(0.35, -0.3, -0.7);
camera.add(weapon);
scene.add(camera);

let score = 0;
let ammo = 30;
let playing = false;

const raycaster = new THREE.Raycaster();

function shoot() {
    if (!playing || ammo <= 0) return;

    ammo--;
    document.getElementById('ammo').textContent = ammo;

    raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
    const hits = raycaster.intersectObjects(targets);

    if (hits.length > 0) {
        const target = hits[0].object;
        scene.remove(target);
        targets.splice(targets.indexOf(target), 1);

        score += 10;
        document.getElementById('score').textContent = score;
    }
}

document.getElementById('startButton').onclick = () => {
    playing = true;
    document.getElementById('startScreen').style.display = 'none';
};

document.addEventListener('mousedown', e => {
    if (e.button === 0) shoot();
});

document.getElementById('fireButton').addEventListener('pointerdown', e => {
    e.preventDefault();
    shoot();
});

let yaw = 0;
let pitch = 0;

document.addEventListener('mousemove', e => {
    if (!playing || document.pointerLockElement !== renderer.domElement) return;

    yaw -= e.movementX * 0.002;
    pitch -= e.movementY * 0.002;
    pitch = Math.max(-1.2, Math.min(1.2, pitch));

    camera.rotation.order = 'YXZ';
    camera.rotation.y = yaw;
    camera.rotation.x = pitch;
});

document.getElementById('startButton').addEventListener('click', () => {
    if (window.matchMedia('(pointer: fine)').matches) {
        renderer.domElement.requestPointerLock();
    }
});

window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
});

function animate() {
    requestAnimationFrame(animate);
    renderer.render(scene, camera);
}

animate();
