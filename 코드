import streamlit as st

# 1. 웹페이지 제목 및 레이아웃 설정
st.set_page_config(page_title="의약품 안전 복용 안내 및 증상 조회", layout="centered")

# 2. 제목 및 소개글 (지정된 타이틀 유지)
st.title("💊 증상으로 약품 추천 및 의약품 안전 복용 확인")
st.write("불편한 증상들을 목록에서 다중 선택하시면 해당하는 추천 약물과 상세한 DUR 복용 지침 및 금기 사항을 즉시 제공합니다.")

# 3. 4가지 약물에 대한 상세 정보 및 확장된 증상 키워드 정의
drug_data = {
    "아세트아미노펜 (Acetaminophen)": {
        "efficacy": "해열 및 가벼운 통증 완화 (감기, 두통, 치통, 근육통 등)",
        "brand_names": "타이레놀정, 게보린쿨다운정, 펜잘큐정, 써스펜좌약, 콜대원코프에스시럽 등",
        "dosage": "성인 기준 1회 500mg~1000mg, 하루 최대 4,000mg(8정) 이내 복용. 매 4~6시간 간격 복용.",
        "precautions": "일일 최대 복용량 초과 시 급성 간부전 및 심각한 간 손상 유발 가능. 감기약 중복 복용 주의.",
        "contraindications": "매일 3잔 이상 정기적으로 음주하는 사람, 심한 간장애 환자는 복용 금지.",
        "therapeutic_duplications": "서방형 제제(타이레놀 ER 등)와 일반 제제를 혼용하거나, 아세트아미노펜이 함유된 종합감기약을 동시 복용하여 과다복용하는 경우를 철저히 방지해야 함.",
        "symptoms": ["두통", "치통", "생리통", "근육통", "열", "발열", "고열", "초기 감기", "관절통", "몸살", "목 통증", "인후통", "요통", "허리통증", "숙취", "술병", "신경통", "통증", "해열"]
    },
    "이소트레티노인 (Isotretinoin)": {
        "efficacy": "다른 치료법으로 호전되지 않는 중증의 여드름(결절성, 낭포성, 응괴성) 치료",
        "brand_names": "로아큐탄연질캡슐, 제로큐탄연질캡슐, 이소티논연질캡슐, 아큐네탄연질캡슐 등",
        "dosage": "체중에 따라 결정 (보통 1일 체중 kg당 0.5mg~1.0mg을 식사와 함께 복용)",
        "precautions": "태아에게 매우 높은 확률로 심각한 기형을 유발함 (임부금기 1등급). 피부 및 입술 건조증, 안구 건조 발생 가능.",
        "contraindications": "임신부, 임신 가능성이 있는 여성, 수유부, 신장 및 간 장애 환자, 비타민 A 과다증 환자 절대 금기.",
        "therapeutic_duplications": "비타민 A 제제와 병용 시 비타민 A 과다증 유발 위험. 테트라사이클린계 항생제(독시사이클린 등)와 병용 시 뇌압 상승 위험이 있어 동시 복용 절대 금지.",
        "symptoms": ["여드름", "피지", "피부 트러블", "좁쌀 여드름", "화농성 피부염", "얼굴 기름기", "결절성 여드름", "붉은 반점", "뾰루지", "모공 막힘", "성인 여드름"]
    },
    "졸피뎀 (Zolpidem)": {
        "efficacy": "성인에서의 불면증 단기 치료 (수면 유도제)",
        "brand_names": "스틸녹스정, 졸피드정, 졸피신정, 스틸레정 등",
        "dosage": "성인 기준 하루 권장량 10mg (고령자 및 간장애 환자는 5mg 권장). 취침 바로 직전에 복용하며, 하루 1회를 초과하지 않음.",
        "precautions": "오남용 시 약물 의존성 및 내성 유발. 복용 후 완전히 깨지 않은 상태에서 일어나는 수면행동(기억상실, 몽유병, 수면운전) 발생 가능.",
        "contraindications": "만 18세 미만 소아 및 청소년, 중증의 호흡부전 환자, 수면무호흡증 환자, 중증의 근무력증 환자 금기.",
        "therapeutic_duplications": "기타 중추신경억제제(항불안제, 다른 수면제, 마약성 진통제 등) 및 알코올과 병용 시 호흡 억제 및 진정 작용이 급격히 증가하여 극도로 위험함.",
        "symptoms": ["잠", "불면증", "수면", "못 자요", "수면장애", "각성", "새벽에 깸", "악몽", "수면 부족", "피로"]
    },
    "세프트리악손 (Ceftriaxone)": {
        "efficacy": "폐렴, 요로감염, 수막염 등 세균 감염성 질환 치료 (3세대 세팔로스포린계 주사 항생제)",
        "brand_names": "트리악손주, 세프트리악손나트륨주, 로세핀주 등",
        "dosage": "보통 성인 1일 1회~2회, 1g~2g을 정맥주사 또는 근육주사로 투여 (의사의 처방 및 원내 투여가 원칙)",
        "precautions": "칼슘을 함유한 수액이나 주사제와 혼합하여 정맥 투여 시 폐와 신장에 치명적인 칼슘 침전물이 형성될 수 있어 주의 필요.",
        "contraindications": "세팔로스포린계 항생제 과민반응 환자, 황달이 있거나 칼슘 투여가 필요한 신생아(생후 28일 미만)에게 투여 절대 금지.",
        "therapeutic_duplications": "칼슘 함유 제제(하트만액, 링거액 등)와의 물리적 배합 금기. 아미노글리코사이드계 항생제와 병용 시 신장 독성 증가 우려.",
        "symptoms": ["염증", "항생제", "폐렴", "방광염", "세균 감염", "상처 염증", "비뇨기염", "패혈증", "수막염", "목부음", "중이염"]
    }
}

# 모든 약물에 정의된 유니크 증상 목록 수집
all_symptoms = sorted(list(set([sym for info in drug_data.values() for sym in info["symptoms"]])))

# 4. 기능 1: 다중 증상 선택 UI
st.markdown("### 🔍 다중 증상 선택 및 약물 추천")
selected_symptoms = st.multiselect(
    "현재 겪고 계신 신체적 증상들을 모두 선택해 주세요:",
    options=all_symptoms,
    placeholder="증상을 선택하세요 (여러 개 선택 가능)"
)

matched_drugs = []
if selected_symptoms:
    for drug_name, details in drug_data.items():
        if any(sym in details["symptoms"] for sym in selected_symptoms):
            matched_drugs.append(drug_name)

    if matched_drugs:
        st.success(f"🎯 선택하신 증상 [{', '.join(selected_symptoms)}] 해결에 적합한 추천 의약품은 다음과 같습니다: **{', '.join(matched_drugs)}**")
    else:
        st.warning("⚠️ 선택하신 증상 조합에 맞는 의약품이 데이터베이스에 없습니다. 목록에서 올바른 증상인지 확인해 보세요.")

# 5. 기능 2: 상세 정보(DUR) 조회할 약물 결정
st.markdown("### 📋 특정 의약품 안전 정보(DUR) 세부 조회")

default_idx = 0
if matched_drugs:
    default_idx = list(drug_data.keys()).index(matched_drugs[0])

selected_drug = st.selectbox(
    "상세 성분 정보를 확인할 약물을 선택하세요:",
    options=list(drug_data.keys()),
    index=default_idx
)

data = drug_data[selected_drug]

# 6. 핵심 정보 구성
st.markdown(f"### 🩺 {selected_drug}")
st.write(f"**🎯 주요 효능:** {data['efficacy']}")
st.write(f"**🏷️ 시중 판매 제품명:** {data['brand_names']}")
st.write(f"**🕒 복용법 및 용량:** {data['dosage']}")

# 7. 주의사항 가독성 강조 블록
st.warning(f"⚠️ **DUR 주요 주의사항 (부작용):**\n{data['precautions']}")
st.error(f"🚫 **병용 및 특정 대상 금기 사항:**\n{data['contraindications']}")
st.info(f"🔄 **성분 중복 및 동일 성분/계열 약물 주의점:**\n{data['therapeutic_duplications']}")
