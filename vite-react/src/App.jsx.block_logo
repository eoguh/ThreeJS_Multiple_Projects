// 3D Block Logo Code

import { Canvas, useFrame } from "@react-three/fiber";
import { OrbitControls, Environment, Lightformer, Edges } from "@react-three/drei";
import { useMemo, useRef } from "react";
import * as THREE from "three";

// Letter outlines are drawn by hand, so no font file is needed
const makeThree = () => {
    const s = new THREE.Shape();
    s.moveTo(-1.2, 1.4);
    s.lineTo(0.6, 1.4);
    s.quadraticCurveTo(1.2, 1.4, 1.2, 0.8);
    s.lineTo(1.2, 0.35);
    s.lineTo(0.9, 0);
    s.lineTo(1.2, -0.35);
    s.lineTo(1.2, -0.8);
    s.quadraticCurveTo(1.2, -1.4, 0.6, -1.4);
    s.lineTo(-1.2, -1.4);
    s.lineTo(-1.2, -0.7);
    s.lineTo(0.4, -0.7);
    s.lineTo(0.4, -0.33);
    s.lineTo(-0.7, -0.33);
    s.lineTo(-0.7, 0.33);
    s.lineTo(0.4, 0.33);
    s.lineTo(0.4, 0.7);
    s.lineTo(-1.2, 0.7);
    s.closePath();
    return s;
};

const makeD = () => {
    const s = new THREE.Shape();
    s.moveTo(-1.15, 1.4);
    s.lineTo(0.35, 1.4);
    s.quadraticCurveTo(1.15, 1.4, 1.15, 0.6);
    s.lineTo(1.15, -0.6);
    s.quadraticCurveTo(1.15, -1.4, 0.35, -1.4);
    s.lineTo(-1.15, -1.4);
    s.closePath();

    const hole = new THREE.Path();
    hole.moveTo(-0.45, 0.72);
    hole.lineTo(0.2, 0.72);
    hole.quadraticCurveTo(0.48, 0.72, 0.48, 0.44);
    hole.lineTo(0.48, -0.44);
    hole.quadraticCurveTo(0.48, -0.72, 0.2, -0.72);
    hole.lineTo(-0.45, -0.72);
    hole.closePath();
    s.holes.push(hole);
    return s;
};

const extrude = {
    depth: 0.55,
    bevelThickness: 0.07,
    bevelSize: 0.05,
    bevelSegments: 3,
    curveSegments: 24,
};

const Letter = ({ makeShape, x }) => {
    const shape = useMemo(makeShape, [makeShape]);
    return (
        <mesh position={[x, 0, 1.57]}>
            <extrudeGeometry args={[shape, extrude]} />
            {/* material-0: front and back faces, material-1: sides and bevel */}
            <meshPhysicalMaterial attach="material-0" color="#0795e3" roughness={0.18} metalness={0.25} clearcoat={1} />
            <meshPhysicalMaterial attach="material-1" color="#17476b" roughness={0.08} metalness={0.9} clearcoat={1} />
            <Edges threshold={25} color="#c9eeff" />
        </mesh>
    );
};

const Logo = () => {
    const ref = useRef(null);

    // delta keeps the speed the same on any screen refresh rate
    useFrame((_, delta) => {
        ref.current.rotation.x += delta * 0.1;
        ref.current.rotation.y += delta * -0.6;
    });

    return (
        <group ref={ref}>
            {/* White cube, turned so one vertical edge faces the camera */}
            <mesh rotation={[0, Math.PI / 4, 0]}>
                <boxGeometry args={[3, 3, 3]} />
                <meshPhysicalMaterial color="#e9eef3" roughness={0.3} metalness={0.1} clearcoat={0.6} />
                <Edges color="#ffffff" />
            </mesh>

            {/* Grey base plate with a light rim */}
            <mesh rotation={[0, Math.PI / 4, 0]} position={[0, -1.58, 0]}>
                <boxGeometry args={[3.15, 0.14, 3.15]} />
                <meshStandardMaterial color="#8d949b" roughness={0.6} />
                <Edges color="#ffffff" />
            </mesh>

            <group rotation={[0, -Math.PI / 4, 0]}>
                <Letter makeShape={makeThree} x={-0.15} />
            </group>
            <group rotation={[0, Math.PI / 4, 0]}>
                <Letter makeShape={makeD} x={0.15} />
            </group>
        </group>
    );
};

const App = () => (
    <Canvas
        style={{ width: "100%", height: "100vh" }}
        camera={{ position: [0, -2.3, 10.7], fov: 35 }}
    >
        <color attach="background" args={["#0f141c"]} />
        <ambientLight intensity={0.6} />
        <directionalLight position={[3, 4, 6]} intensity={1.5} />

        {/* Studio light panels that create the glossy reflections */}
        <Environment resolution={256}>
            <Lightformer intensity={3} position={[0, 4, 4]} scale={[8, 2, 1]} />
            <Lightformer intensity={2} position={[-6, 0, 2]} rotation-y={Math.PI / 2} scale={[6, 3, 1]} />
            <Lightformer intensity={2} position={[6, 0, 2]} rotation-y={-Math.PI / 2} scale={[6, 1, 1]} />
            <Lightformer intensity={1} position={[0, -5, 2]} rotation-x={-Math.PI / 2} scale={[8, 3, 1]} />
        </Environment>

        <Logo />
        <OrbitControls />
    </Canvas>
);

export default App;

// 3D Block Logo Code